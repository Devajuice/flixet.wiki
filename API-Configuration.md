# API Configuration

Flickster uses The Movie Database (TMDB) API to fetch movie and TV show data.

## Getting TMDB API Key

1. Go to [TMDB website](https://www.themoviedb.org/)
2. Create an account or sign in
3. Navigate to Settings → API
4. Request an API key (free for personal use)
5. Copy your API key

## Environment Variables

Create `.env.local` file:
```env
# Required:
NEXT_PUBLIC_TMDB_API_KEY=your_tmdb_api_key_here

# Optional:
NEXT_PUBLIC_SITE_URL=http://localhost:3000/
```

## API Endpoints Used

### Movies
- `/movie/popular` - Popular movies
- `/movie/top_rated` - Top rated movies
- `/movie/upcoming` - Upcoming movies
- `/movie/{id}` - Movie details
- `/movie/{id}/credits` - Cast and crew

### TV Shows
- `/tv/popular` - Popular TV shows
- `/tv/top_rated` - Top rated shows
- `/tv/{id}` - TV show details
- `/tv/{id}/credits` - Cast and crew

### Search
- `/search/multi` - Search movies and TV shows
- `/search/movie` - Search movies only
- `/search/tv` - Search TV shows only

### Discover
- `/discover/movie` - Discover movies with filters
- `/discover/tv` - Discover TV shows with filters

## API Rate Limits

- **Free Tier**: 40 requests per 10 seconds
- **Daily Limit**: Typically unlimited for personal use
- Implement caching to reduce API calls

## Best Practices

1. **Cache responses** - Store frequently accessed data
2. **Error handling** - Handle API failures gracefully
3. **Loading states** - Show spinners during API calls
4. **Fallback data** - Have default content ready
5. **Monitor usage** - Track API call counts

## Example API Call

```js
const API_KEY = process.env.NEXT_PUBLIC_TMDB_API_KEY;
const BASE_URL = 'https://api.themoviedb.org/3';

async function getPopularMovies() {
const response = await fetch(
${BASE_URL}/movie/popular?api_key=${API_KEY}&page=1
);
const data = await response.json();
return data.results;
}
```