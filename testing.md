this should be a list

1. first thing
2. second thing
   1. a sub thing
   4. another
      1. more nesting!
         1. even more
            1. once again
3. Start a build by running the following command on local
`oc -n build start-build <REPO_NAME> --env SOURCE_REF=<YOUR_BRANCH_NAME> --env REBUILD=true`
SOURCE_REF is the branch you want to build from. To do a snapshot build of CKST-333 on on ck-meded-test-app, you would run:
`oc -n build start-build ck-meded-test-app --env SOURCE_REF=CKST-333 --env REBUILD=true`
6. Back in the openShift web console, in builds, you'll see a list of all available repos. Locate the one in question, and navigate to its page. There, you'll see snapshot builds. Assessment snapshot builds typically take about 8 - 10 minutes to build.