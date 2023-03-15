This page recapitulates our plan for the future of Phobos, in order of implementation:

| Project  | Description  | Status  |
|---|---|---|
| Device fair share               | implement a mechanism for equal partitioning of requests between devices  |  ongoing |
| Locate with compatibility check |  check at locate if a host has compatible devices for the media the object is on |  done |
| Deprecated stats                | retrieve information about the number of deprecated objects on a medium  | ongoing  |
| Extent migration                | migrate extents from one medium to another  | ongoing  |
| Repack/cleanup                  | complete deletion of an object and its extent from the system and media  | ongoing  |
| Tape Library Controler                             |   |  ongoing |
| Multi-library support           | support multiple libraries in a single Phobos instance  |  ongoing |
| Erasure Coding                  |  implementation of an Erasure Coding storage layout |   |
| Grouped put                     |  group multiple put requests into a single one and optimize medium usage |   |
| Auto tags                       | have a pool of untagged tapes that can be selected and tagged when the number of tapes of a given tag drops to 0  |   |
| Mandatory tagging               | define a set of tags that must be specified at put (manage communities of users)  |   |
| Internal HSM management         |  manage HSM requests from one storage tier to another |   |
| Disaster recovery               | recovering the database and information about objects and such after a failure  |   |
| RAO implementation              | take into account the Recommended Access Order on tapes  |   |
| Server-client                   | allow remote commands to be executed on a Phobos node  |   |