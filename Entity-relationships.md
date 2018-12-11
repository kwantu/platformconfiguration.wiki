Created by Mark Besaans on 2018-12-11 at 8:55 SAST.

This page describes the **relationships between** the list of Entities that constitute the Kwantu Platform.

The following table lists the relationships:

| Entity | Relationship | Entity |
|--------|--------------|--------|
| App | defined by an | App-Config-file |
| App | Is adopted by| Community |
| App-Config-file | defines an | App |
| Community | adopts | App |
| Community | defined by a | Community-Config-file |
| Community | is in a | Root-Community |
| Community-Config-file | defines a | Community |
| Profile | On a |  Server |
| Root-Community | has many | Community |
| Root-Community | is hosted on a | Server |
| Server | has a | Root-Community |
| Server | Has a | Profile |

