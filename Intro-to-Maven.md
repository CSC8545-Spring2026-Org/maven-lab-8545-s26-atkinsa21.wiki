# Intro to Maven Lab Report
## Part 1 - Setup Maven Project in Eclipse
Step 14) The project contains the standard Maven parallel main/test directories,`src/main/java/edu/studio` and `src/test/java/edu/studio`, in addition to a `Maven Dependencies` folder.
Step 15) Key sections within the pom.xml are the project identifications (including groupId/artifactId), properties, plugins, and any dependencies.

## Part 2 - Maven Build Lifecycle
Step 2) From the console, it looks like it downloaded all of Maven's clean plugins and ran `clean:3.2.0:clean`. It then deleted my `target` folder.

Step 3a-d) My build was successful, and all compiled classes are now in `target/classes`. There is only one compiled source class (`ConsoleApp.class`), and that is what I would expect since that's the only .java file within the source code. See screenshot below.

<img width="940" height="311" alt="Screenshot 2026-03-24 at 7 33 30 PM" src="https://github.com/user-attachments/assets/190d9ad6-1825-43b3-af2a-19cc5e764512" />

Step 4) After running Maven clean again, only the compiled class was removed.

Step 5a-d) Now the test class was compiled and is in `target/test-classes/edu/studio/sample`. Only one test was run (edu.studio.sample.SampleTest), which passed. The plugins that were used in the test phase were `resources:3.3.1:resources`, `compiler:3.13.0:compile`, `resources:3.3.1:testResources`, `compiler:3.13.0:testCompile`, and `surefire:3.5.5:test`. 

Step 6a-c) The final output of the package phase is building the `maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar`. The maven-assembly-plugin was used to produce the jar with dependencies. The .jar archive has the compiled `ConsoleApp.class` in `edu/studio/sample` and the `META-INF` directory with the pom.xml and pom.properties (in `/maven/edu.studio/maven-lab`). This is what I would expect since I see the compiled source code (without the test classes) and the dependencies/plugins needed as described in the pom.xml.

Step 7b) The output of the application during execution was "Hello Maven". 
