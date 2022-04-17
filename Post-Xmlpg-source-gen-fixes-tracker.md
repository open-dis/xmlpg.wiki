Xmlpg gets you close to, but not exactly at, the final code for a working DIS spec implementation.
There are some manual changes that should be made.
These used to be tracked as patches in each language repo that were re-applied after re-running Xmlpg.
However Xmlpg reached a state that was generating a stable language output and instead patches (commits) started being applied directly to each code repository.
Consequently the only record of patches now is the commit history.
The problem is that often the same issue and solution applies to all the open-dis language implementations.

The following table is an attempt at listing all these issues and solutions (with commit or PR ref, unit test, and sample PDU). 
By tracking them in this manner it increases the likelihood of keeping the languages synchronized and improving the stability and usefulness of the language implementations.

| Issue | open-dis-java | open-dis-cpp | open-dis-js | open-dis-python | open-dis-csharp |
| --- | --- |--- |--- |--- |--- |
| `Pdu#getLength` should return `Pdu#getMarshalledSize` instead of the `length` field | Yes/No ref | Yes/No ref | Yes/No ref | Yes/No ref |Yes/No ref |

