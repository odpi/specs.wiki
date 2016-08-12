Our current plan is to deliver the first publicly consumable artifact of the next release of ODPi by Hadoop World Strata NY (9/26-9/30). This gives us total of 6 weeks which is more like 4 weeks of development time + 2 weeks for individual member companies testing time.

I would like to invite all the parties who plan to directly contribute to HCFS specification efforts to a "Sprint Planning" so that we can lock the exact scope and start tracking it via ODPi JIRA.

At this point, here's what I suggest we try to accomplish:
    0. Have a guided walkthrough for Apache Hadoop HCFS spec:
             https://hadoop.apache.org/docs/r2.7.2/hadoop-project-dist/hadoop-common/filesystem/
        and its corresponding test suite:
             https://github.com/apache/hadoop-common/tree/branch-2/hadoop-common-project/hadoop-common/src/test/java/org/apache/hadoop/fs/contract

    1. During #0 keep track of the gaps that come up in the HCFS scope and coverage
        when it comes to the usecases identified by OPDi member. Have all these gaps
        recorded as ODPi JIRAs. Note, this required a certain amount of homework to
        be done ahead of time by the member companies reviewing the spec and tests.

    2. Given the high-level scope outlined by Scott in his original email in this thread,
        come up with a skeletal section/sub-section plan for the Runtime Spec when it
        comes to HCFS concerns. Start tracking completion of various Subsections as
        ODPi JIRAs.

    3. Have a demo/POC of the existing HCFS test suite hooked up to the current ODPi
        test harness. Identify that gaps and start tracking them as ODPi JIRAs.

    4. Talk through missing testcases/missing implementations for custom filesystems and
        file ODPi JIRAs to track work on developing missing functionality.

For #0 it would be really great if somebody from the HDFS core team (Chris? Matt?) could lead
the session in the style of a guided paper study group. I can provide input and demos on how
to integrate these tests into ODPi testsuite as well. Please volunteer to be a guide by directly
replying to this email.