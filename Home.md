# Targets-io LRlauncher
## ([Targets-io](https://github.com/dmoll1974/targets-io) helper tool for automating LR2Graphite)
Tool for performance test pipelining:
- running LoadRunner load tests from command prompt or CI tool like Jenkins
- sending start, keepalive and end test events to Targets-io
- running LR2Graphite to export metrics to Graphite (so implicitely to Targets-io)
- validate requirements of test result via Targets-io  

In a CD/CD environment it is necessary to fully automate (performance) testing. This tool is a wrapper (or the glue) to automate processes which otherwise should be executed manually.

Next: [Prerequisites](https://github.com/ogarling/LR2Graphite/wiki/1.-Prerequisites)