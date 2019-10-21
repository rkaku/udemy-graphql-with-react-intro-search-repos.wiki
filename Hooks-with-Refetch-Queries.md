# App Component Function

## Constants

`const PER_PAGE`

`const QUERY_VARIABLES`

`const [state, setState] = useState(QUERY_VARIABLES)`

## Methods

`const handleChange`

`const goPrevious`

`const goNext`

## Component Functions

### Search Results Component < App

`const SearchResults`

useQuery from '@apollo/react-hooks'

GRAPHQL from './graphql'

state, setState <- useState <- QUERY_VARIABLES

goPrevious <- PER_PAGE

goNext <- PER_PAGE

### Star Count Component < App

`const StarCount`

state

node <- Search Result Component < App

### Star Status Component < Star Count Component < App

`const StarStatus`

addOrRemoveStar <- Star Count Component < App

node <- Star Count Component < App

## App Component

### Apollo Provider Component

### Search Form

### Search Results Component