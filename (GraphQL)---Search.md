GraphQL API v4 > [Query][1] > Connections > search 

[1]: https://developer.github.com/v4/query/ "https://developer.github.com/v4/query/"

# search (SearchResultItemConnection!)
##### > Connections > search

after	String	

before	String	

first	Int	

last	Int	

query	String!	

type	SearchType!	<-


# SearchType
##### > search > SearchType

ISSUE

REPOSITORY

USER <-


# (SearchResultItemConnection!)
##### > search (SearchResultItemConnection!) > SearchResultItemConnection

codeCount (Int!)

edges ([SearchResultItemEdge])

issueCount (Int!)

nodes ([SearchResultItem]) <-

pageInfo (PageInfo!)

repositoryCount (Int!)

userCount (Int!)

wikiCount (Int!)


# ([SearchResultItem])
##### > nodes ([SearchResultItem]) > SearchResultItem

App

Issue

MarketplaceListing

Organization <<<---

PullRequest

Repository

User <<<---


# Organization
##### > SearchResultItem > [Organization][2]
[2]: https://developer.github.com/v4/object/organization/ "https://developer.github.com/v4/object/organization/"

Implements

Connections

[Fields][3] <-

[3]: https://developer.github.com/v4/object/organization/#fields "https://developer.github.com/v4/object/organization/#fields"

# User
##### > SearchResultItem > [User][4]
[4]: https://developer.github.com/v4/object/user/ "https://developer.github.com/v4/object/user/"

Implements

Connections

[Fields][5] <-

[5]: https://developer.github.com/v4/object/user/#fields "https://developer.github.com/v4/object/user/#fields"