GraphQL API v4 > [Query][1] > Connections > search 

[1]: https://developer.github.com/v4/query/ "https://developer.github.com/v4/query/"

# search (SearchResultItemConnection!)

after	String	

before	String	

first	Int	

last	Int	

query	String!	

type	SearchType!	<-


# SearchType

ISSUE

REPOSITORY

USER <-


# SearchResultItemConnection

codeCount (Int!)

edges ([SearchResultItemEdge])

issueCount (Int!)

nodes ([SearchResultItem]) <-

pageInfo (PageInfo!)

repositoryCount (Int!)

userCount (Int!)

wikiCount (Int!)


# SearchResultItem

App

Issue

MarketplaceListing

Organization <-

PullRequest

Repository

User <-


# Organization

Implements

Connections

Fields <-


# User

Implements

Connections

Fields <-