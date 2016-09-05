# TG Consultancy Checklist

## Contents

1. [Abstract](#abstract)
2. [What to do when starting consultancy](#what-to-do-when-starting-consultancy)
3. [What to do before creating pull request](#what-to-do-before-creating-pull-request)
4. [What to do when criticising a pull request](#what-to-do-when-criticising-a-pull-request)
5. [TODO](#todo)

-----------------------------------------------------------------------------

## Abstract

This document provides some checklists in an environmentally friendly format for preparing and finalising TG-related consultancy activities.

-----------------------------------------------------------------------------

## What to do when starting consultancy

1. If the TG source is available:

   1.1. Update it (generally from the develop branch).

   1.2. ```$ mvn clean```

   1.3. ```$ mvn eclipse:clean```

   1.4. ```$ mvn -DdownloadSources="true" -DdownloadJavadocs="true" eclipse:eclipse```

   1.5. ```$ mvn clean install```

   1.6. In Eclipse select all TG modules.

   1.7. Refresh (press F5 or right-click and select Refresh from the popup menu).

   1.8. From the Eclipse menu select Project - Clean, select (or ensure they are selected) the modules from step 1.6, click OK.

   1.9. Any errors at this stage are probably not your fault, and should be brought to the attention of the project (mis-)manager.

2. Checkout or create the feature branch in, which you will be working.

3. Update to ensure all changes have arrived: ```$ git pull```

4. ```$ mvn clean```

5. ```$ mvn eclipse:clean```

6. ```$ mvn -DdownloadSources="true" -DdownloadJavadocs="true" eclipse:eclipse```

7. In Eclipse select all application modules (e.g. ttgams-dao, ttgams-pojo-bl, ttgams-web-server, ttgams-web-ui).

8. Refresh (press F5 or right-click and select Refresh from the popup menu).

9. From the Eclipse menu select Project - Clean, select (or ensure they are selected) the modules from step 7, click OK.

10. Run PopulateDb for the project in, which you are working. This is to ensure that it is working before you start making changes. Any unexpected errors at this stage are probably not your fault.

    10.1. If there are any unexpected errors they will need to be brought to the attention of the project (mis-)manager, and probably enhanced before further consultancy can take place.

11. Run all unit tests for the project in, which you are working. This is to ensure that they are working before you start making changes. Any unexpected errors at this stage are probably not your fault.

    11.1. If there are any unexpected errors they will need to be brought to the attention of the project (mis-)manager, and probably enhanced before further consultancy can take place.

-----------------------------------------------------------------------------

## What to do before creating pull request

1. Run PopulateDb for the project in, which you are working. **Ensure it is successful.**

2. Run all unit tests for the project in, which you are working. **Ensure they all pass.**

   _At this stage it should be the case that the work you have done is successful in and of itself._

3. Merge from develop (or from the appropriate ancestor branch).

4. Run PopulateDb again. **Ensure it is successful.**

   4.1. If it is not successful, it could indicate that some errors were committed into the develop (or ancestor) branch, or that your changes are incompatible with other changes already committed/merged into the develop branch.

   4.2. Any errors you are pretty sure you did not cause should be brought to the attention of the project (mis-)manager.

   4.3. Any errors you probably did cause will need to be enhanced before starting the commit process again.

5. Run all unit tests again. **Ensure they all pass.**

   5.1. If any do not pass, it could indicate that some errors were committed into the develop (or ancestor) branch, or that your changes are incompatible with other changes already committed/merged into the develop branch.

   5.2. Any errors you are pretty sure you did not cause should be brought to the attention of the project (mis-)manager.

   5.3. Any errors you probably did cause will need to be enhanced before starting the commit process again.

6. Commit your changes, ensuring that the commit message is not repetitive, is not too short, is not too long, and reflects the changes that were made.

7. Push the changes upwind.

-----------------------------------------------------------------------------

## What to do when criticising a pull request

1. Update the feature branch from the develop branch (even if there are no conflicts).

-----------------------------------------------------------------------------

## TODO

- [X] Nothing.

