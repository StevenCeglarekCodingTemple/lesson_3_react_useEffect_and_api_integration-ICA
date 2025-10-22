# In-Class Assignment: Movie Search App

## Objective
Build a movie search application that demonstrates useEffect, API integration, and proper state management for loading and error states.

## Requirements

### Core Features
1. **Search Input**: A text input field for entering movie titles
2. **Search Button**: Trigger the API call when clicked
3. **Loading State**: Show a loading indicator while fetching data
4. **Error Handling**: Display error messages if the API call fails
5. **Movie Display**: Show search results in a clean, organized format

### Technical Requirements
- Use `useEffect` to handle the API call
- Implement proper loading and error states
- Use the OMDB API (or similar free movie API)
- Display at least: movie title, year, poster image, and plot summary
- Handle empty search results gracefully

## Starter Code

```jsx
import { useState, useEffect } from 'react';
import './MovieSearch.css'; // Optional: for styling

function MovieSearch() {
  // TODO: Add your state variables here
  // - searchTerm: string for the search input
  // - movies: array for the search results
  // - loading: boolean for loading state
  // - error: string for error messages

  // TODO: Add useEffect for API call
  // - Should trigger when search button is clicked
  // - Handle loading, success, and error states
  // - Use async/await for the API call

  // TODO: Add event handlers
  // - handleSearch: function to trigger the search
  // - handleInputChange: function to update search term

  return (
    <div className="movie-search">
      <h1>Movie Search</h1>
      
      {/* TODO: Add search input and button */}
      <div className="search-container">
        <input
          type="text"
          placeholder="Enter movie title..."
          // TODO: Add value and onChange props
        />
        <button onClick={handleSearch}>
          Search
        </button>
      </div>

      {/* TODO: Add loading state */}
      {loading && (
        <div className="loading">
          <p>Searching for movies...</p>
        </div>
      )}

      {/* TODO: Add error state */}
      {error && (
        <div className="error">
          <p>Error: {error}</p>
        </div>
      )}

      {/* TODO: Add movie results */}
      <div className="movie-results">
        {/* TODO: Map through movies and display them */}
      </div>
    </div>
  );
}

export default MovieSearch;
```

## API Setup

### Option 1: OMDB API (Recommended)
1. Go to [http://www.omdbapi.com/](http://www.omdbapi.com/)
2. Get a free API key
3. Use this endpoint: `http://www.omdbapi.com/?apikey=YOUR_KEY&s=SEARCH_TERM`

### Option 2: TMDB API (Alternative)
1. Go to [https://www.themoviedb.org/settings/api](https://www.themoviedb.org/settings/api)
2. Create an account and get an API key
3. Use this endpoint: `https://api.themoviedb.org/3/search/movie?api_key=YOUR_KEY&query=SEARCH_TERM`

## Implementation Steps

### Step 1: Set Up State (10 minutes)
```jsx
const [searchTerm, setSearchTerm] = useState('');
const [movies, setMovies] = useState([]);
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);
```

### Step 2: Create Event Handlers (10 minutes)
```jsx
const handleInputChange = (e) => {
  setSearchTerm(e.target.value);
};

const handleSearch = () => {
  if (searchTerm.trim()) {
    // TODO: Trigger the API call
  }
};
```

### Step 3: Implement useEffect (15 minutes)
```jsx
useEffect(() => {
  // TODO: Add your API call logic here
  // Remember to:
  // 1. Set loading to true at the start
  // 2. Make the API call
  // 3. Handle success and error cases
  // 4. Set loading to false when done
}, [/* TODO: What should trigger this effect? */]);
```

### Step 4: Add JSX for Results (10 minutes)
```jsx
{movies.map(movie => (
  <div key={movie.imdbID} className="movie-card">
    <img 
      src={movie.Poster} 
      alt={movie.Title}
      onError={(e) => e.target.src = '/placeholder.jpg'}
    />
    <h3>{movie.Title}</h3>
    <p>Year: {movie.Year}</p>
    <p>Type: {movie.Type}</p>
  </div>
))}
```

## Expected Output

Your app should:
- Show a search input and button
- Display "Searching for movies..." when loading
- Show error messages if something goes wrong
- Display movie cards with posters, titles, and years
- Handle empty search results with a friendly message

## Bonus Challenges

### Easy
- Add a "Clear Results" button
- Show the total number of results found
- Add basic styling to make it look good

### Medium
- Implement search on Enter key press
- Add a debounced search (search as you type)
- Show "No results found" when search returns empty

### Hard
- Add pagination for multiple pages of results
- Create a movie details modal/page
- Save favorite movies to localStorage
- Add search history

## Common Issues & Solutions

### Issue: Infinite re-renders
**Solution**: Make sure your useEffect has the correct dependency array

### Issue: API calls not working
**Solution**: Check your API key and endpoint URL

### Issue: Images not loading
**Solution**: Add error handling for broken image URLs

### Issue: Search not triggering
**Solution**: Make sure your button click handler is properly connected

## Submission

1. Create a new file called `MovieSearch.jsx` in your project
2. Implement all the core features
3. Test with different movie titles
4. Make sure error handling works (try searching for "asdfghjkl")
5. Show your working app to the instructor

## Success Criteria

- ✅ Search input and button work
- ✅ Loading state is displayed
- ✅ Error handling works
- ✅ Movies are displayed correctly
- ✅ Code is clean and well-commented
- ✅ No console errors

## Time Limit
45 minutes total
- 10 minutes: State setup
- 10 minutes: Event handlers
- 15 minutes: useEffect and API call
- 10 minutes: Display results

Good luck! 🎬
