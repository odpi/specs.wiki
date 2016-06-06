# What is ODPi Compliance

ODPi compliance as an Apache Hadoop distribution indicates that your product adheres to the specifications outlined by the ODPi. Currently, Apache Hadoop distributions can become ODPi Runtime compliant.

# How to test for compliance

0. Review the latest released [ODPi Runtime Spec](https://github.com/odpi/specs/blob/v1.0.0/ODPi-Runtime.md).
1. Download the [latest acceptance test suite](http://repo.odpi.org/ODPi/1.0/acceptance-tests/).
2. Unzip the test package on the primary machine on your Hadoop cluster you wish to test.
3. Install links on the primary machine on your Hadoop cluster you wish to test ( Either grab source from http://links.twibright.com/download.php or use the command below to install )

    ```
    sudo yum install links
    ```

4. Run the tests, optionally outputing the results to a text file

    ```
    ./run_itest.sh > testresults.txt
    ```

4. If the test pass, issue a pull request with the text output in a file using the naming convention: $HADOOP_VERSION-$OS-$ARCH-$SPECVERSION.txt to this repository.
5. A member of the ODPi TSC will review and merge in.
6. A member of the ODPi marketing team will follow up with trademark assets and guidelines for advertising ODPi compliance.