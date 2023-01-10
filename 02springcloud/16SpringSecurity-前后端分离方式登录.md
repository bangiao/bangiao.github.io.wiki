---
title: "16SpringSecurity-前后端分离方式登录"
date: 2022-11-25 15:50:50
categories: "springcloud"
tags: 
    - springsecurity
    - 认证
    - 登录
    - 源码分析
    - 过滤器
    - mybatis
    - 图片验证码
    - JSON
theme: nico
---

# `SpringSecurity`系列

## 使用`JSON`格式登录



两种方式: 

1. 重写`UsernamePasswordAuthenticationFilter`过滤器
2. 自定义登录`controller rest`





### 重写`UsernamePasswordAuthenticationFilter`过滤器



#### 思路



`JSON`格式登录, 前端认证的信息转发到后端后一定是一个`JSON`格式字符串, 存储在`request`请求内, 我们只要在`Spring Security`的过滤器链中找到抓取`request`请求的过滤器类的方法重写掉就好, 接着添加到`Spring Security`中



![image-20221124175929306](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211241851680.png)



#### 步骤



1. 继承`UsernamePasswordAuthenticationFilter`
2. 添加到Spring Security



- 继承

```java

public class LoginFilter extends UsernamePasswordAuthenticationFilter {
	
	@Resource
	private ObjectMapper objectMapper;
	
	@Override
	public Authentication attemptAuthentication(HttpServletRequest request, HttpServletResponse response) throws AuthenticationException {
		if (!"POST".equals(request.getMethod())) {
			throw new ValidateCodeException("Authentication method not supported: " + request.getMethod());
		}
		// 拿到 session 验证码
		HttpSession session = request.getSession();
		String verifyCode = (String) session.getAttribute("verify_code");
		
		if (MediaType.APPLICATION_JSON_VALUE.equalsIgnoreCase(request.getContentType()) || MediaType.APPLICATION_JSON_UTF8_VALUE.equalsIgnoreCase(request.getContentType())) {
			// 判断是否为JSON类型请求
			Map<String, Object> loginMap = new HashMap<>();
			// 获取request中的JSON
			try {
				loginMap = objectMapper.readValue(request.getInputStream(), Map.class);
			} catch (IOException e) {
				e.printStackTrace();
			}
			// 验证码验证
			String code = (String) loginMap.get("code");
			validCode(code, verifyCode);
			// 拿到用户和密码
			String username = (String) loginMap.get(getUsernameParameter());
			username = (username != null) ? username.trim() : "";
			String password = (String) loginMap.get(getPasswordParameter());
			password = (password != null) ? password : "";
			UsernamePasswordAuthenticationToken authRequest = UsernamePasswordAuthenticationToken.unauthenticated(username,
					password);
			setDetails(request, authRequest);
			return this.getAuthenticationManager().authenticate(authRequest);
		} else {
			// 验证码验证
			String code = (String) request.getAttribute("code");
			validCode(code, verifyCode);
			String username = obtainUsername(request);
			username = (username != null) ? username.trim() : "";
			String password = obtainPassword(request);
			password = (password != null) ? password : "";
			UsernamePasswordAuthenticationToken authRequest = UsernamePasswordAuthenticationToken.unauthenticated(username,
					password);
			setDetails(request, authRequest);
			return this.getAuthenticationManager().authenticate(authRequest);
		}
		
	}
	
	private void validCode(String code, String verifyCode) {
		if (StringUtils.isBlank(verifyCode)) {
			throw new ValidateCodeException("请重新申请验证码!");
		}
		// 拿到 request 验证码
		if (StringUtils.isBlank(code)) {
			throw new ValidateCodeException("验证码不能为空!");
		}
		// 对比
		if (!StringUtils.equalsIgnoreCase(verifyCode, code)) {
			throw new ValidateCodeException("验证码不对!");
		}
	}
}
```



- 添加



```java
@Configuration
public class SecurityConfig {
   
   @Bean
   public ObjectMapper objectMapper() {
      return new ObjectMapper();
   }
   
   @Bean
   public UserDetailsService userDetailsService() {
      return new MybatisUserDetailsService();
   }
   
   @Bean
   public AuthenticationManager authenticationManager() {
      DaoAuthenticationProvider daoAuthenticationProvider = new DaoAuthenticationProvider();
      daoAuthenticationProvider.setUserDetailsService(userDetailsService());
      // 这里表示另一个数据源
//    daoAuthenticationProvider.setUserDetailsService(userDetailsService02());
      return new ProviderManager(daoAuthenticationProvider);
   }
   
   @Bean
   public PasswordEncoder passwordEncoder() {
      return PasswordEncoderFactories.createDelegatingPasswordEncoder();
   }
   
   @Bean
   LoginFilter loginFilter() throws Exception {
      LoginFilter loginFilter = new LoginFilter();
      loginFilter.setFilterProcessesUrl("/login");
      loginFilter.setUsernameParameter("username");
      loginFilter.setPasswordParameter("password");
      loginFilter.setAuthenticationManager(authenticationManager());
      loginFilter.setAuthenticationSuccessHandler(new MyAuthenticationSuccessHandler());
      loginFilter.setAuthenticationFailureHandler(new MyAuthenticationFailureHandler());
      return loginFilter;
   }
   
   @Bean
   public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
      return httpSecurity
            .addFilterAt(loginFilter(), UsernamePasswordAuthenticationFilter.class)
            .authorizeHttpRequests()
            .antMatchers("/verify-code").permitAll()
            .anyRequest().authenticated()
            .and()
            .formLogin()
            .defaultSuccessUrl("/hello", true)
            .permitAll()
            .and()
            .logout()
            .logoutUrl("/logout")
            .logoutSuccessUrl("/login")
            .clearAuthentication(true)
            .invalidateHttpSession(true)
            .and()
            .exceptionHandling().authenticationEntryPoint(new MyAuthenticationEntryPoint())
            .and()
            .build();
   }
   
}
```



```java
import org.springframework.http.MediaType;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;
/**
 * 未登录但访问需要登录的接口异常回调
 */
public class MyAuthenticationEntryPoint implements AuthenticationEntryPoint {
    @Override
    public void commence(HttpServletRequest request, HttpServletResponse response, AuthenticationException e) throws IOException, ServletException {
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        PrintWriter out = response.getWriter();
        out.write("您未登录，请先登录！");
        out.flush();
        out.close();
    }
}

import org.springframework.http.MediaType;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.security.authentication.LockedException;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.authentication.AuthenticationFailureHandler;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;
/**
 * 登录失败回调
 */
public class MyAuthenticationFailureHandler implements AuthenticationFailureHandler {
    @Override
    public void onAuthenticationFailure(HttpServletRequest request, HttpServletResponse response, AuthenticationException e) throws IOException, ServletException {
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        PrintWriter out = response.getWriter();
        String msg = "";
        if (e instanceof LockedException) {
            msg = "账户被锁定，请联系管理员!";
        }
       else if (e instanceof BadCredentialsException) {
            msg = "用户名或者密码输入错误，请重新输入!";
        }
        out.write(e.getMessage());
        out.flush();
        out.close();
    }
}

import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.http.MediaType;
import org.springframework.security.core.Authentication;
import org.springframework.security.web.authentication.AuthenticationSuccessHandler;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;

/**
 * 登录成功回调
 */
public class MyAuthenticationSuccessHandler implements AuthenticationSuccessHandler {

    @Override
    public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response, Authentication authentication) throws IOException, ServletException {
        Object principal = authentication.getPrincipal();
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        PrintWriter out = response.getWriter();
        out.write(new ObjectMapper().writeValueAsString(principal));
        out.flush();
        out.close();
    }

}
```



这样做了之后, 首页打不开, 原因在这里

```java
return httpSecurity
            .addFilterAt(loginFilter(), UsernamePasswordAuthenticationFilter.class)
            .authorizeHttpRequests()
```

`addFilterAt`函数不能放置在前面, 在认证请求后才有登录功能, 代码改下

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
   return httpSecurity
         .authorizeHttpRequests()
         .antMatchers("/verify-code").permitAll()
         .anyRequest()
         .authenticated()
         .and()
         .formLogin()
         .defaultSuccessUrl("/hello", true)
         .permitAll()
         .and()
         .logout()
         .logoutUrl("/logout")
         .logoutSuccessUrl("/login")
         .clearAuthentication(true)
         .invalidateHttpSession(true)
         .and()
         .csrf()
         .disable()
         .addFilterAt(loginFilter(), UsernamePasswordAuthenticationFilter.class) // addFilterAt 必须在后面, 不能放在前面, 否则会出错
         .build();
}
```

