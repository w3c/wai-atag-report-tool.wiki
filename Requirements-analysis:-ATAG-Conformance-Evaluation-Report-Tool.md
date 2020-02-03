## Introduction

With this tool, users can report the state of their authoring tool's accessibility, using [ATAG](https://w3.org/TR/ATAG2) as the measurement.  It takes people through the specification step by step. They can also **export** evaluations, and **import** previous ones.

This will help **collect data** for the [Authoring Tools List](https://wai-authoring-tools.netlify.com/authoring-tools) created as part of the broader goals around authoring tools accessibility in the [WAI-Guide](https://www.w3.org/WAI/about/projects/wai-guide/) project.

## Audience

- people who are developers working for an authoring tool vendor
- people in an (open source) authoring tool community (like Drupal, WordPress, Moodle)
- people who want to review an authoring tool before committing to using/purchasing it


## Desired functionality

### Prototype:

- is a wizard that takes user through all of the eight ATAG 2 guidelines, each guideline is a 'step' in the process
- within each guideline, user can specify conformance level of each of the success criteria: NOT CHECKED, PASSED, FAILED, NOT PRESENT or CANNOT TELL. 
- within each guideline, user can specify 'observations made' 
- for each guideline, there is a link to the guideline in specification 
- user can save their results as a JSON file

(This prototype will look like the WAI website and use its CSS where possible.)

### Other features

(to be prioritised)

- users can upload a previously used JSON file
- Include this tool within WAI website
- Filter by A, AA, AAA
- Save as HTML
- Add information like report title, executive summary
- Use tool in multiple languages

## Purpose

To assist auditors and developers with reviewing the conformance of authoring tools to the ATAG standard, to help increase the use and adoption of ATAG.

This tool will also be used to collect data to help build a [list of authoring tools with support for accessibility](https://github.com/w3c/wai-authoring-tools).


## Timeline

- Prototype (pre-EOWG involvement): ready in Week 51
- First version ready for EOWG feedback in Week 2  (“Eagle Review”)
- Subsequent versions ready in Week 5, Week 8, Week 11, depending on which 'other features' are prioritised, and the amount of feedback


## Dependencies/considerations

- Needs to go through EOWG review and approval process

## Technical implementation

- Tool strictly adheres to our accessibility standards
- Tool is built in JavaScript, in a front-end UI framework that deals with data handling (keeping track of what has been reported so far)
- Tool uses modular components that can easily be reused by other tools, including but not limited to those that deal with accessibility standard conformance
- Needs to fit well into existing W3C/WAI websites, so what this project adds needs to be minimal and only reinvent wheels where needed, and is specifically aimed at using existing wheels where possible (existing means the Jekyll-based framework almost all of the WAI site runs on)