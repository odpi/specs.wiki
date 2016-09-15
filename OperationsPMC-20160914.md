Notes from the ODPi Operations PMC 9/14 meeting

Attendees: Roman Shaposhnick, Tim Thorpe

1) Kerberos documentation

Tim will contact Sumit for an update on this.

Sumit updated the operations spec to point to https://github.com/apache/ambari/blob/trunk/ambari-server/docs/security/kerberos/kerberos_descriptor.md

This should contain enough information for this release.

2) Monitoring, alerts, widgets

Tim will try to look at alerts and widgets.  Tim added a bit of information for monitoring.

3) Ambari python scripts, stack-select/conf-select and hooks

File jiras on all of the above, including refactoring odpi stack to install under versioned directories.  All of this will be out of scope for the current operation spec.

    Task ODPI-189 - Document Ambari python scripts
    Task ODPI-190 - Document stack-select and conf-select
    Task ODPI-191 - Document stack hooks
    Task ODPI-192 - ODPi service install should be refactored to install into versioned directories

4) Inheritance (stack, service, extension)

Tim will attempt to fill in some information for stacks and services.  Some of this will fall out of scope for this release.

5) Versioning the wiki documentation (locked wiki or PDF)

Leaning towards a PDF.

6) Test harness

We need to think about what can actually be tested.