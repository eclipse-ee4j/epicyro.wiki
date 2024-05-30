- [x] Organization Name ("Organization") and, if applicable, URL
  Eclipse Foundation
- [x] Product Name, Version and download URL (if applicable)
  * [Epicyro 3.1.0](https://github.com/eclipse-ee4j/epicyro/releases/download/3.1.0-RELEASE/epicyro-3.1.0.jar)
  * [Eclipse Glassfish 8.0.0-M6](https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/8.0.0-M6/glassfish-8.0.0-M6.zip) (JDK 21)
   * [Eclipse Glassfish 8.0.0-JDK-17-M6](https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/8.0.0-JDK17-M6/) (JDK 17)
- [x] Specification Name, Version and download URL
  [Jakarta Authentication, 3.1](https://jakarta.ee/specifications/authentication/3.1/)
- [x] TCK Version, digital SHA-256 fingerprint and download URL
  [Jakarta Authentication TCK 3.1](https://www.eclipse.org/downloads/download.php?file=/security/jakartaee11/staged/eftl/jakarta-authentication-tck-3.1.0.zip), SHA-256: `f4e594f025320592159f1a5603259780f47271b0233b75c44abd975f5d9c719e`
- [ ] Public URL of TCK Results Summary
  https://github.com/eclipse-ee4j/epicyro/wiki/Jakarta-Authentication-3.1-TCK-Epicyro-Results
- [x] Any Additional Specification Certification Requirements
  None
- [x] Java runtime used to run the implementation
  * openjdk version "21.0.2" 2024-01-16 OpenJDK Runtime Environment (build 21.0.2+13-58) OpenJDK 64-Bit Server VM (build 21.0.2+13-58, mixed mode, sharing)
  * openjdk version "17.0.2" 2022-01-18 OpenJDK Runtime Environment (build 17.0.2+8-86) OpenJDK 64-Bit Server VM (build 17.0.2+8-86, mixed mode, sharing)
- [x] Summary of the information for the certification environment, operating system, cloud, ...
  Debian GNU/Linux 10 (buster)
- [x] By checking this box I acknowledge that the Organization I represent accepts the terms of the [EFTL](https://www.eclipse.org/legal/tck.php).
- [x] By checking this box I attest that all TCK requirements have been met, including any compatibility rules.

## Results

### JDK 21

```
SHA256_GF=a22c2cadfc49307424d0f87da3f9916b23e066a1344f9bfda3de7820929b5af6
GF_download=https://jakarta.oss.sonatype.org/content/repositories/staging/org/glassfish/main/distributions/glassfish/8.0.0-M6/glassfish-8.0.0-M6.zip
COORDINATES_AUTHENTICATION_API=artifactId=jakarta.authentication-api groupId=jakarta.authentication version=3.1.0
SHA256_EPICYRO=94992f7e23a6a6ec3c265e9c649c6d7ad448516a251c0c6c6225214ddc33c007
COORDINATES_EPICYRO=artifactId=epicyro groupId=org.glassfish.epicyro version=3.1.0
SHA256_TCK=f4e594f025320592159f1a5603259780f47271b0233b75c44abd975f5d9c719e
********************************************************************************
Completed running tests.
Number of Tests Failed      = 
Number of Tests with Errors = 
********************************************************************************
JDK_VERSION=openjdk version "21.0.2" 2024-01-16 OpenJDK Runtime Environment (build 21.0.2+13-58) OpenJDK 64-Bit Server VM (build 21.0.2+13-58, mixed mode, sharing)
OS_DETAILS=PRETTY_NAME="Debian GNU/Linux 10 (buster)" NAME="Debian GNU/Linux" VERSION_ID="10" VERSION="10 (buster)" VERSION_CODENAME=buster ID=debian HOME_URL="https://www.debian.org/" SUPPORT_URL="https://www.debian.org/support" BUG_REPORT_URL="https://bugs.debian.org/"

[INFO] Reactor Summary:
[INFO] 
[INFO] Jakarta Authentication TCK - common 1.0-SNAPSHOT ... SUCCESS [  8.584 s]
[INFO] Jakarta Authentication TCK - main 3.1.0 ............ SUCCESS [ 23.248 s]
[INFO] Jakarta Authentication TCK - basic-authentication 3.1.0 SUCCESS [ 16.984 s]
[INFO] Jakarta Authentication TCK - custom principal 3.1.0  SUCCESS [ 13.740 s]
[INFO] Jakarta Authentication TCK - programmatic-authentication 3.1.0 SUCCESS [ 12.252 s]
[INFO] Jakarta Authentication TCK - lifecycle 3.1.0 ....... SUCCESS [ 12.740 s]
[INFO] Jakarta Authentication TCK - wrapping 3.1.0 ........ SUCCESS [ 12.374 s]
[INFO] Jakarta Authentication TCK - register-session 3.1.0  SUCCESS [ 12.906 s]
[INFO] Jakarta Authentication TCK - async-authentication 3.1.0 SUCCESS [ 13.843 s]
[INFO] Jakarta Authentication TCK - status-codes 3.1.0 .... SUCCESS [ 12.316 s]
[INFO] Jakarta Authentication TCK - dispatching 3.1.0 ..... SUCCESS [ 12.716 s]
[INFO] Jakarta Authentication TCK - dispatching JSF CDI 3.1.0 SUCCESS [ 16.521 s]
[INFO] Jakarta Authentication TCK - ejb-propagation 3.1.0 . SUCCESS [ 15.261 s]
[INFO] Jakarta Authentication TCK - ejb-register-session 3.1.0 SUCCESS [ 14.769 s]
[INFO] Jakarta Authentication TCK - authorization-propagation 3.1.0 SUCCESS [ 12.993 s]
[INFO] Jakarta Authentication TCK - invoke EJB and CDI 3.1.0 SUCCESS [ 15.732 s]
[INFO] Jakarta Authentication TCK - Profile SPI Parent 3.1.0 SUCCESS [  0.955 s]
[INFO] Jakarta Authentication TCK - Profile SPI Common 3.1.0 SUCCESS [  1.576 s]
[INFO] Jakarta Authentication TCK - Profile SPI Servlet 3.1.0 SUCCESS [ 13.625 s]
[INFO] Jakarta Authentication TCK - Profile SPI SOAP 3.1.0  SUCCESS [ 18.888 s]
[INFO] Jakarta Authentication TCK - Signature Test 3.1.0 .. SUCCESS [  5.928 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS

```

### JDK 17

```
[INFO] Reactor Summary:
[INFO] 
[INFO] Jakarta Authentication TCK - common 1.0-SNAPSHOT ... SUCCESS [  6.217 s]
[INFO] Jakarta Authentication TCK - main 3.1.0 ............ SUCCESS [ 26.243 s]
[INFO] Jakarta Authentication TCK - basic-authentication 3.1.0 SUCCESS [ 23.562 s]
[INFO] Jakarta Authentication TCK - custom principal 3.1.0  SUCCESS [ 18.998 s]
[INFO] Jakarta Authentication TCK - programmatic-authentication 3.1.0 SUCCESS [ 16.710 s]
[INFO] Jakarta Authentication TCK - lifecycle 3.1.0 ....... SUCCESS [ 17.952 s]
[INFO] Jakarta Authentication TCK - wrapping 3.1.0 ........ SUCCESS [ 16.512 s]
[INFO] Jakarta Authentication TCK - register-session 3.1.0  SUCCESS [ 17.685 s]
[INFO] Jakarta Authentication TCK - async-authentication 3.1.0 SUCCESS [ 20.081 s]
[INFO] Jakarta Authentication TCK - status-codes 3.1.0 .... SUCCESS [ 16.767 s]
[INFO] Jakarta Authentication TCK - dispatching 3.1.0 ..... SUCCESS [ 16.570 s]
[INFO] Jakarta Authentication TCK - dispatching JSF CDI 3.1.0 SUCCESS [ 23.604 s]
[INFO] Jakarta Authentication TCK - ejb-propagation 3.1.0 . SUCCESS [ 19.740 s]
[INFO] Jakarta Authentication TCK - ejb-register-session 3.1.0 SUCCESS [ 19.016 s]
[INFO] Jakarta Authentication TCK - authorization-propagation 3.1.0 SUCCESS [ 17.471 s]
[INFO] Jakarta Authentication TCK - invoke EJB and CDI 3.1.0 SUCCESS [ 21.697 s]
[INFO] Jakarta Authentication TCK - Profile SPI Parent 3.1.0 SUCCESS [  1.412 s]
[INFO] Jakarta Authentication TCK - Profile SPI Common 3.1.0 SUCCESS [  2.275 s]
[INFO] Jakarta Authentication TCK - Profile SPI Servlet 3.1.0 SUCCESS [ 18.672 s]
[INFO] Jakarta Authentication TCK - Profile SPI SOAP 3.1.0  SUCCESS [ 21.706 s]
[INFO] Jakarta Authentication TCK - Signature Test 3.1.0 .. SUCCESS [  8.343 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS

SHA256_GF=3e8ee85bb7e6c664bc53e6c65bbb65254c806e568f84afd0ad6cf2f121eede8e
GF_download=https://jakarta.oss.sonatype.org/content/repositories/staging/org/glassfish/main/distributions/glassfish/8.0.0-JDK17-M6/glassfish-8.0.0-JDK17-M6.zip
COORDINATES_AUTHENTICATION_API=artifactId=jakarta.authentication-api groupId=jakarta.authentication version=3.1.0
SHA256_EPICYRO=94992f7e23a6a6ec3c265e9c649c6d7ad448516a251c0c6c6225214ddc33c007
COORDINATES_EPICYRO=artifactId=epicyro groupId=org.glassfish.epicyro version=3.1.0
SHA256_TCK=f4e594f025320592159f1a5603259780f47271b0233b75c44abd975f5d9c719e
********************************************************************************
Completed running tests.
Number of Tests Failed      = 
Number of Tests with Errors = 
********************************************************************************
JDK_VERSION=openjdk version "17.0.2" 2022-01-18 OpenJDK Runtime Environment (build 17.0.2+8-86) OpenJDK 64-Bit Server VM (build 17.0.2+8-86, mixed mode, sharing)
OS_DETAILS=PRETTY_NAME="Debian GNU/Linux 10 (buster)" NAME="Debian GNU/Linux" VERSION_ID="10" VERSION="10 (buster)" VERSION_CODENAME=buster ID=debian HOME_URL="https://www.debian.org/" SUPPORT_URL="https://www.debian.org/support" BUG_REPORT_URL="https://bugs.debian.org/"
```