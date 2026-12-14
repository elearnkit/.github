# eLearnKit

Open-source tools for developers building learning management systems and course platforms.

## Choose a library

| Task | Library | Language |
| --- | --- | --- |
| Inspect a course package before import, validate its manifest, and find the launch URL | [eLearning Parser for Java](https://github.com/jcputney/elearning-module-parser) | Java 17+ |
| Run SCORM content in a browser and track learner progress | [scorm-again](https://github.com/jcputney/scorm-again) | JavaScript and TypeScript |

The parser reads **SCORM 1.2, SCORM 2004, AICC, cmi5, and xAPI/TinCan** packages.
The runtime supports **SCORM 1.2 and SCORM 2004**.

For example, an LMS can use the parser at import time to build a course outline and store
the launch URL. When a learner opens a SCORM course, the LMS can use scorm-again to
handle the course’s runtime calls and save progress between sessions.

## Get involved

[Report a parser issue](https://github.com/jcputney/elearning-module-parser/issues) ·
[Report a runtime issue](https://github.com/jcputney/scorm-again/issues) ·
[Suggest an improvement to eLearnKit](https://github.com/elearnkit/.github/issues)
