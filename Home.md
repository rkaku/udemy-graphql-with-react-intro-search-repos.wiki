# search (SearchResultItemConnection!)

after	String	

before	String	

first	Int	

last	Int	

query	String!	

type	SearchType!	@@@


# SearchType

ISSUE

REPOSITORY

USER @@@


# SearchResultItemConnection

codeCount (Int!)

edges ([SearchResultItemEdge])

issueCount (Int!)

nodes ([SearchResultItem]) @@@

pageInfo (PageInfo!)

repositoryCount (Int!)

userCount (Int!)

wikiCount (Int!)


# SearchResultItem

App

Issue

MarketplaceListing

Organization @@@

PullRequest

Repository

User @@@


# User

Implements

Connections

Fields @@@


# Organization

Implements

Connections

Fields @@@