GraphQL API v4 > [Query][1] > Connections > search 

[1]: https://developer.github.com/v4/query/ "https://developer.github.com/v4/query/"

# search (SearchResultItemConnection!)
###### > Connections > search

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

Organization <-

PullRequest

Repository

User <-


# Organization
##### > SearchResultItem > Organization

Implements

Connections

Fields <=


# User
##### > SearchResultItem > User

Implements

Connections

Fields <=