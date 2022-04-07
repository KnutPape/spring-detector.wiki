
You can write search patterns on your own - you only have to write a json file. 
The tools will use the local version of the vulnerability spec if a file named vulnerabilities.json is found in the execution directory.

The json File should follow this format:


    {
    "Vulnerabilities": [
      {
        "name":"CVE-2022-22965",
        "description": "Spring Framework RCE via Data Binding on JDK 9+",
        "remediation": "1. Downgrade Java to Java 8.x OR 2. Update spring to version 5.2.20+ / 5.3.18+ OR Update Tomcat to latest version",
        "remediationVersion": "5.2.19..5.2.99;5.3.17",
        "remediations": [
             {"file":"spring-webflux", "version": "5.2.19", "sha256": "00a5c086732d4f27fffabd03a90b9e764143e10845d72c745fcb4b4cca2c2340"},
             {"file":"spring-webflux", "version": "5.3.17", "sha256": "985c75d219c492a8b7ac5a8bb8c0dacebc31ef9cf95597270165a3e29547419f"},
             {"file":"spring-webmvc", "version": "5.2.19", "sha256": "c30c5d66f28333f93851415fd88db44f3406f185d89917ad159707d15ae68710"},
             {"file":"spring-webmvc", "version": "5.3.17", "sha256": "6cf77c887c3a683659466c6b33f41e296f3e4ed79e091cc214eba247fc1fcaec"}
         ],
         "manifestEntries": [
           {"name":"spring-mvc", "key": "Implementation-Title", "expectedvalue": "spring-webmvc" },
           {"name":"spring-mvc", "key": "Specification-Title", "expectedvalue": "spring-webmvc" },
           {"name":"spring-mvc", "key": "Bundle-Name", "expectedvalue": "spring-webmvc" },
           {"name":"spring-webflux", "key": "Implementation-Title", "expectedvalue": "spring-webflux" },
           {"name":"spring-webflux", "key": "Specification-Title", "expectedvalue": "spring-webflux" },
           {"name":"spring-webflux", "key": "Bundle-Name", "expectedvalue": "spring-webflux" },
           {"name":"spring-beans", "key": "Implementation-Title", "expectedvalue": "spring-beans" },
           {"name":"spring-beans", "key": "Specification-Title", "expectedvalue": "spring-beans" },
           {"name":"spring-beans", "key": "Bundle-Name", "expectedvalue": "spring-beans" }
         ],
  	    "fingerprints": [
             {"file":"spring-webflux", "version": "5.0.0", "sha256": "534c2e1bc7c4df900e7aef2e7495d3c1fd2dccc48ac2b8b099ac6b5ed52af852"},
             {"file":"spring-webflux", "version": "5.0.10", "sha256": "158e630d388d311c98d3e37dbb09cebbc0edeb9367a95cca8067d65d4c9851ac"}
         ]
       }
     ]
    }

- One file can include descriptions for more than one vulnerability.
- The first 3 sections (name, description, remediation) are text fields describing the vulnerability.

A vulnerability needs to identify files which are vulnerable. 
This means searching for a file and rating a specific version as save / vulnerable.
There are different options for search and you can combine all of them:
- You can search / compare files by hash-value
-- the section fingerprints is a list of hash-values of vulnerable files
-- the section remediations lists fingerprints of known save files
- jar-specific: you can read filename and version from a Manifest inside the jar file. For this you can specify search patterns in the manifestEntries section to identify vulnerable files.
- finally you can identify files by there name and version
-- the file names from the fingerprint section are used for searching files by name
-- if possible the version is extracted from the filename
- remediationVersion: This section is a ; sepearated list of versions which are safe. If there are different development branches you can specify ranges of save versions. Examle: 2.3.1..2.99.99;3.1.56
-- all other versions of files we have found by name / manifest entry are rated as vulnerable.

