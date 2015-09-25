The unit and integration test suites are the primary facility for testing the code. 

This page serves as a record of regression testing performed for certain releases - especially those with large changes, package reorganizations or significant feature addition.

**Release: 1.0.RC5**

This is a major Spring Security release. It is important to exercise each of the Stormpath supplied controller endpoints in a number of scenarios, including ID Site enabled & disabled.

We also want to ensure that Stormpath specified controller endpoints are *not* secured by Spring Security, even if the developer specifies that `/**` should be secured.

**stormpath-default-spring-boot-starter**

- [ ] t

| endpoint | ID Site Disabled | ID Site Enabled |
| /login | - [ ]  | - [ ] t |

**stormpath-spring-boot-starter**
**stormpath-spring-security-spring-boot-starter**
**stormpath-spring-security-webmvc-spring-boot-starter**
**stormpath-thymeleaf-spring-boot-starter**
**stormpath-webmvc-spring-boot-starter**