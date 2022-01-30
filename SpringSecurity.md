# SpringSecurity

## 非推奨_DBアクセス無しでloginする方法

* authentication-managerにて、userをspring-security.xml内で定義する
* パスワードはaaaaa11111

```
	<sec:http>
		<sec:form-login />
		<sec:intercept-url pattern="/login/**"
			access="permitAll" />  <!-- (3) -->
		<sec:intercept-url pattern="/**"
			access="isAuthenticated()" /> <!-- (4) -->
		<sec:logout />
		<sec:access-denied-handler
			ref="accessDeniedHandler" />
		<sec:custom-filter ref="userIdMDCPutFilter"
			after="ANONYMOUS_FILTER" />
		<sec:session-management />
	</sec:http>

<!-- 
	<sec:authentication-manager /> -->

	<sec:authentication-manager>
		<sec:authentication-provider>
			<sec:user-service>
				<sec:user name="demo" password="{pbkdf2}ebc7f251c4da48771442c55a0c64848983311eb663db01d8706403eee5f86eb30c1d0b24bc230aad" authorities="ROLE_USER" />
			</sec:user-service>
		</sec:authentication-provider>
	</sec:authentication-manager>
```
