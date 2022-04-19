Xmlpg gets you close to, but not exactly at, the final code for a working DIS spec implementation.
There are some manual changes that should be made after running Xmlpg.
These changes used to be tracked as Unix patch files within each language repo.
During the "old days" when Xmlpg was in heavy development, Xmlpg was re-run regularly and the patch files were reapplied to the output as the process.
However Xmlpg reached a state that the generated output was good enough, and the Xmlpg was not being re-run and changes that adressed issues were being proposed to the language implementations from the community and recorded as git commits.
Thus the growing divide over the output of the Xmlpg tool and the git repositories grew.
The challenge then became backporting a change from one language to all the other languages too.
Obviously this quickly became a lot of work and was also error prone. 
It was easy to forget if a change had been backported to one, some, or all language implementations.
Transparency was required.

The following table is an attempt at gaining that transparency.
The table will represent an analysis into key changes have been made to each language, and where else they have been applied.

By tracking this it increases awareness and eventually as the changes are backparted to each language, the parity of the languages implementations. e.g. a newly found issue in one language is likely an issue that needs to be address in all languages too.

Table instructions:
1. Instead of a simple yes/no, point at a commit ref or line ref if possible.
2. Every one of these changes should also include a unit test with sample pdu.

| Change | open-dis-java | open-dis-cpp | open-dis-javascript | open-dis-python | open-dis-csharp |
| --- | --- |--- |--- |--- |--- |
| `Pdu#getLength` should return `Pdu#getMarshalledSize` instead of the `length` field | Yes | Yes | No | No | No |

