                                       Технические задачи для команды
Этап IV. Добавление авторизации и определение permissions к контроллерам*

Теперь пришло время добавить авторизацию.

Обязательные требования к выполнению задания следующие:

1. Анонимный пользователь может:

получать список объявлений.

2. Авторизованный пользователь может:

получать список объявлений,
получать одно объявление,
создавать объявление,
редактировать и удалять свое объявление,
получать список комментариев,
создавать комментарии,
редактировать/удалять свои комментарии.
Помимо обязательных, есть дополнительные требования проекта — роль и права администратора.

Администратор может:

дополнительно к правам пользователя редактировать или удалять объявления и комментарии любых других пользователей.
К выполнению обязательно создание анонимного пользователя и пользователя со всеми перечисленными возможностями. Роль администратора дополнительная в реализации проекта и будет существенным плюсом при оценке задания.

В результате задача будет считаться выполненной при условии:

что фронт-часть приложения выполняет все вышеперечисленные функции,
запросы с Postman с неправильным паролем или логином должны отваливаться с кодом 401 или 403.
Рекомендации по выполнению этапа IV

Первым делом нужно раскомментировать

https://github.com/skypro-backend/example-for-graduate-work/blob/8a9a695ecba6d9a33456c9979f2c8b32c8ab07c1/src/main/java/ru/skypro/homework/WebSecurityConfig.java#L41 ,

если вы этого еще не сделали.

Так как вы еще не знакомились с таким понятием, как авторизация ([https://ru.wikipedia.org/wiki/%D0%90%D0](https://ru.wikipedia.org/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)) и аутентификация ([https://ru.wikipedia.org/wiki/%D0%90%D1](https://ru.wikipedia.org/wiki/%D0%90%D1%83%D1%82%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F)), в проекте болванки уже есть настроенная basic-аутентификация.

За настройки авторизационного контекста отвечает класс WebSecurityConfig и зависимость spring-boot-starter-security в pom-файле.

О Spring security можно почитать по ссылкам:

Basic авторизация в Spring: [https://docs.spring.io/spring-security/reference/servlet/authentication/](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/basic.html)
Документация в общем: https://docs.spring.io/spring-security/reference/servlet/getting-started.html
Статья на русском про security: [https://habr.com/](https://habr.com/ru/company/otus/blog/488418/)
Для того чтобы делать запросы в ваше приложение, в хедер запроса нужно добавить:

Authorization: Basic user password
где user — это имя пользователя, а password — это пароль пользователя.

Для того чтобы протестировать ваш бэк в Postman, во вкладке запроса Authorization нужно проставить

Type = Basic Auth
и указать логин с паролем.



За настройку security-контекста отвечает:

@Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
                .csrf().disable()
                .authorizeHttpRequests((authz) ->
                        authz
                                .mvcMatchers(AUTH_WHITELIST).permitAll()
                                .mvcMatchers("/ads/**", "/users/**").authenticated()

                )
                .cors().disable()
                .httpBasic(withDefaults());
        return http.build();
    }
За добавление пользователя по умолчанию отвечает:

@Bean
    public InMemoryUserDetailsManager userDetailsService() {
        UserDetails user = User.withDefaultPasswordEncoder()
                .username("user@gmail.com")
                .password("password")
                .roles("USER")
                .build();
        return new InMemoryUserDetailsManager(user);
    }
Как видно, у пользователя есть имя (email), пароль и роль. Бин из кода выше хранит пользователей в памяти приложения. При желании можно сделать так, чтобы пользователь хранился в БД. Для этого вместо

InMemoryUserDetailsManager

надо использовать

JdbcUserDetailsManager
 ([https://docs.spring.io/spring-security/site/docs](https://docs.spring.io/spring-security/site/docs/3.2.8.RELEASE/apidocs/org/springframework/security/provisioning/JdbcUserDetailsManager.html)).

Теперь о том, как можно получить имя пользователя из авторизационных данных.

Самый простой способ — в метод контроллера передать 
Authentication authentication
, и у него уже есть метод 
getName
, который выдает имя пользователя.

Пример:

@PostMapping("/set_password")
 public NewPassword setPassword(@RequestBody NewPassword newPassword, Authentication authentication) {
     NewPassword resultPassword = new NewPassword();
     authService.changePassword(
                     authentication.getName(),
                     newPassword.getCurrentPassword(),
                     newPassword.getNewPassword()
             )
             .ifPresent(resultPassword::setCurrentPassword);
     return resultPassword;
 }
На данном этапе работы над проектом нужно добавить ограничение на уровне бэкенд-части. Даже если фронт-часть проекта позволяет сделать что-то пользователю в роли USER, то запрос должен отваливаться на уровне бэкенд-части, если по ТЗ пользователь это не может делать.

Для этого можно использовать аннотацию PreAuthorize либо другую из статьи (https://www.baeldung.com/spring-security-method-security).