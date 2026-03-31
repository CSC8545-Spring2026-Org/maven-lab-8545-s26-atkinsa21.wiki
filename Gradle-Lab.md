# Gradle Lab Report
## Opening Questions
<img width="467" height="84" alt="image" src="https://github.com/user-attachments/assets/253a57ba-918f-41b0-a68c-4e52c38ff145" />

**[Link to Repo](https://github.com/CSC8545-Spring2026-Org/gradle-tutorial-8545-s26-atkinsa21)**

## Maven -> Gradle Questions
1. All new files generated from `gradle init` include the standard Gradle project directory structure:

<img width="274" height="404" alt="Screenshot 2026-03-31 at 1 38 26 PM" src="https://github.com/user-attachments/assets/f6259985-c23b-4ba7-82b3-b5f6047a4071" />

2. When comparing the `pom.xml` to the `build.gradle.kts` files, the first noticeable difference is that Gradle's project build file is so much easier to read and more compact than Maven's pom file. I notice that you don't have to specify any version information in `build.gradle`, and I think there is the option to specify versions in a separate configuration file, or Gradle will resolve dependencies for you by searching for the most recent version.
Another major difference is that `build.gradle` will have all test methods executed during its build and is directly runnable from the build file. This is very different from Maven's pom.xml file, where only the junit.jupiter dependency is specified, and all tests are located in the parallel `src/test` directory. 
<img width="1325" height="825" alt="Screenshot 2026-03-31 at 1 39 46 PM" src="https://github.com/user-attachments/assets/5752cf05-0de6-4e0b-a66a-cb4b88795bec" />



