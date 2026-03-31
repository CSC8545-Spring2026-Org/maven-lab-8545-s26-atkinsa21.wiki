# Intro to Maven Lab Report
## Part 1 - Setup Maven Project in Eclipse
Step 14) The project contains the standard Maven parallel main/test directories,`src/main/java/edu/studio` and `src/test/java/edu/studio`, in addition to a `Maven Dependencies` folder.
Step 15) Key sections within the pom.xml are the project identifications (including groupId/artifactId), properties, plugins, and any dependencies.

## Part 2 - Maven Build Lifecycle
Step 2) From the console, it looks like it downloaded all of Maven's clean plugins and ran `clean:3.2.0:clean`. It then deleted my `target` folder.

Step 3a-d) My build was successful, and all compiled classes are now in `target/classes`. There is only one compiled source class (`ConsoleApp.class`), and that is what I would expect since that's the only .java file within the source code. See screenshot below.

<img width="940" height="311" alt="Screenshot 2026-03-24 at 7 33 30 PM" src="https://github.com/user-attachments/assets/190d9ad6-1825-43b3-af2a-19cc5e764512" />

Step 4) After running Maven clean again, only the compiled class was removed.

Step 5a-d) Now the test class was compiled and is in `target/test-classes/edu/studio/sample`. Only one test was run (edu.studio.sample.SampleTest), which passed. The plugins that were used in the test phase were `resources:3.3.1`, `compiler:3.13.0`, and `surefire:3.5.5`. 

Step 6a-c) The final output of the package phase is building the `maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar`. The maven-assembly-plugin was used to produce the jar with dependencies. The .jar archive has the compiled `ConsoleApp.class` in `edu/studio/sample` and the `META-INF` directory with the pom.xml and pom.properties (in `/maven/edu.studio/maven-lab`). This is what I would expect since I see the compiled source code (without the test classes) and the dependencies/plugins needed as described in the pom.xml.

Step 7b) The output of the application during execution was "Hello Maven".

# Advanced Maven Lab Report
## Part 1 - Use Checkstyle via Maven
1. Checkstyle config is located as a plugin under the `<build>/<plugins>` section.
2. The checkstyle config file is in `src/main/resources`.
## Part 2 - Maven Site
1. Running `checkstyle:checkstyle` goal outputs the checkstyle warnings in the console and also creates a `target/reports/checkstyle.html` file with the same warnings report. 
2. a) Running `checkstyle:check` with `failOnViolation` set to false executes the same checkstyle audit as before and completes the build.

   b) Running `checkstyle:check` with `failOnViolation` set to true checks for violations. Since some were found, the goal halts execution. 
3. The violations found were:

[WARNING] src/main/java/edu/studio/sample/AdvancedMavenSampleApp.java:[27,22] (blocks) EmptyBlock: Must have at least one statement.

[WARNING] src/main/java/edu/studio/sample/AdvancedMavenSampleApp.java:[30,14] (blocks) EmptyBlock: Must have at least one statement.

[WARNING] src/main/java/edu/studio/sample/AdvancedMavenSampleApp.java:[37,9] (coding) EmptyStatement: Empty statement.

3. The `index.html` file has a project information and project reports section. Project information outlines the dependencies, plugin management, the plugins used, and a general summary.

4. The project reports section includes checkstyle, surefire, source xref, and test source xref overviews.

   a) Checkstyle outlines the violations found.

   b) Surefire reviews the tests run on the source code and the results from each one. For this project, only `SomeTest` was run and shows that it passed.

   c) Both Source Xref and Test Source Xref are hyperlinks to the SNAPSHOT references (Javadocs) of the project, which would list any packages, classes, and the source code.

## Part 3 - Import Existing Maven Project: Unirest-Java
1. Test -> 
<img width="697" height="565" alt="Screenshot 2026-03-31 at 11 20 45 AM" src="https://github.com/user-attachments/assets/86110dd7-dfcf-47b2-a6ed-5d9b89603bce" />

2. Clean -> 
<img width="667" height="278" alt="Screenshot 2026-03-31 at 11 21 51 AM" src="https://github.com/user-attachments/assets/0773f5b4-f45d-4b72-a262-c3fdf3370f41" />

3. Install -> Successfully built the .jar files.
<img width="467" height="80" alt="Screenshot 2026-03-31 at 11 26 33 AM" src="https://github.com/user-attachments/assets/856dda2e-1a5e-4c06-b6ac-0aacf37524a3" />


**Final Remarks:** Overall, I learned how to further customize the pom.xml to output more than the standard results from each goal. For example, I didn't know you could generate html reports for testing, checkstyle, overall project summaries, and I'm sure many more plugins. I find that reviewing concrete summary reports makes it easier to understand the information outputted to the console, which gets long very quickly. It could also be beneficial to give those html files to project tech leads or anyone less technical for an easy-to-digest report. 

