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
##### search > SearchType

ISSUE

REPOSITORY <-

USER

# (SearchResultItemConnection!)
##### search (SearchResultItemConnection!) > SearchResultItemConnection

codeCount (Int!)

edges ([SearchResultItemEdge]) <-

issueCount (Int!)

nodes ([SearchResultItem])

pageInfo (PageInfo!) <-

repositoryCount (Int!) <=

userCount (Int!)

wikiCount (Int!)

# ([SearchResultItemEdge])
##### > edges ([SearchResultItemEdge]) > SearchResultItemEdge

cursor (String!) <=

node (SearchResultItem) <-

textMatches ([TextMatch])

# (SearchResultItem)
##### > node (SearchResultItem) > SearchResultItem

App

Issue

MarketplaceListing

Organization

PullRequest

Repository <<<---

User

# Repository
##### > SearchResultItem > [Repository][2]
[2]: https://developer.github.com/v4/object/repository/ "https://developer.github.com/v4/object/repository/"

Implements

Connections

Fields [@][2] <-

# (PageInfo!)
##### > (SearchResultItemConnection!) > pageInfo (PageInfo!) > PageInfo

endCursor (String) <=

hasNextPage (Boolean!) <=

hasPreviousPage (Boolean!) <=

startCursor (String) <=