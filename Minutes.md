## Directions and template
Here, you will find minutes from ss3sim developer meetings organized by date. Dates in the table of contents are linked to their corresponding headers and minutes below. 
The following is a template for each correspondence you wish to document:
### yyyy-mm-dd
Subject - Type of correspondence - Comma-separated participant list
* Add date to table of contents using [yyyy-mm-dd](#yyyy-mm-dd)
* Write content in either paragraph or bullet-point format
* Commit with the following leading text minutes(yyyy-mm-dd): Subject and brief summary
***

## Table of contents
* [2019-10-04](#2019-10-04)
* [2019-10-23](#2019-10-23)
* [2019-11-18](#2019-11-18)
***

## Dates
### 2019-10-04
Project boards - Email - k-doering-NOAA, kellijohnson-NOAA

Need to separate issues (user driven) vs. development notes by using project boards instead of just issues for both sets of topics. Separating the two will, hopefully, decrease the number of users dropping off of the repository because of too many emails. Lastly, there needs to be a single place where anyone can look back and refresh their memory on what was said between developers during meetings and maybe also to summarize email chains.
* **issues** should be for code developments that are in the works, user questions, and found bugs
* **project boards** should be for organization of who is doing what and what will be done in the future, focused on keeping development organized with clear deadlines and assigned tasks
* **wiki Minutes** will document minutes from developer meetings and email chains
  * kellijohnson-NOAA tried using a project board, but it was a failure
  * kellijohnson-NOAA decided on using the developer portion of the wiki to store notes because they are easier to read here than in a project board
* a time line will help keep kellijohnson-NOAA on track and give other developers a clear guide on when things should be completed

### 2019-10-23
Testing - In person - iantaylor-NOAA, k-doering-NOAA, kellijohnson-NOAA

Met to discuss an email thread initiated by k-doering-NOAA about Travis-CI and her experience with SSMSE, which led to multiple topics about testing code.
#### Testing
* Tests are a good thing even if it appears that something is working (e.g., k-doering-NOAA wrote new tests for old functions in ss3sim and found bugs that no one knew existed)
* Don't worry about slowing the package down by writing 'checks' inside of functions
* Tests are formal tests to see if checks work, where checks are inside of functions
* No package is perfect but it is good to have goals
* In theory all packages should have tests
* ss3sim should have tests that run SS
* Examples also count as tests! It is one potential way of doing integrative testing. They should all work, even if enclosed in `\dontrun{}` or `\donttest{}`
#### Package [uncoupling](https://www.tidyverse.org/articles/2018/10/devtools-2-0-0/#conscious-uncoupling)
* Should [r4ss](github.com/r4ss/r4ss) be split into multiple packages; there is a lot to maintain in r4ss and people have a hard time remembering what all of the functions are; more functions should be made without @output
* What should constitute a package and when should things be split up?
#### Jenkins
Testing of things within VLAB will require Jenkins and Travis-CI is only free on publicly available repositories. kellijohnson-noaa talked to Todd Hay, suggested by k-doering-NOAA, and he said that both Will and Sarah know Jenkins and would be happy to help set up Stock Synthesis in this capacity.

### 2019-11-18
Conditional age at length - Google Chat - kellijohnson-NOAA, k-doering-NOAA

We want to add back capabilities to simulate CAAL data and use CAAL in the EM into ss3sim, but how to do this needs to be considered carefully. There are (at least) 2 problems to consider:
1. Sampling from expected values from Stock Synthesis is not the technically correct way to do this. The correct way would be to sample from the population, but sampling from the population instead of expected values may be difficult.
2. Even though they are often treated as such, tows are not completely independent. It would be good to have the capabilities to not treat tows as independent when sampling from the operating model (OM) to add more realism.

Before generating code to add back in CAAL capabilities, we should consider code in the sampling branch, A. Punt's FORTRAN implementation of simulating CAAL data, and the past ss3sim code (using ss 3.24), as well as the issues identified.