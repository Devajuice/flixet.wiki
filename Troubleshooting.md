# Troubleshooting

Common issues and solutions for Flixet.

## Build Issues

### ❌ "useSearchParams needs Suspense boundary"

**Error:**
`useSearchParams() should be wrapped in a suspense boundary`

**Solution:**
```js
import { Suspense } from 'react';

export default function SearchPage() {
return (
<Suspense fallback={<div>Loading...</div>}>
<SearchContent />
</Suspense>
);
}
```

### ❌ "Module not found"

**Solution:**
```bash
# Clear cache and reinstall
rm -rf node_modules .next
npm install
npm run dev
```

## API Issues

### ❌ API Key Invalid

**Check:**
1. API key is correct in `.env.local`
2. Variable starts with `NEXT_PUBLIC_`
3. Restart development server after adding env variables

### ❌ Rate Limit Exceeded

**Solutions:**
- Implement caching
- Reduce API calls
- Add loading states
- Use pagination

## Styling Issues

### ❌ Buttons Full Width on Mobile

**Solution:**
```css
.button-group {
display: flex;
gap: 1rem;
flex-wrap: wrap;
}

@media (max-width: 768px) {
.button-group {
flex-direction: column;
}
}
```

### ❌ Border Property Conflicts

**Error:**
`Removing style property during rerender`

**Solution:**
Use separate border properties:
```css
border-width: 2px;
border-style: solid;
border-color: transparent;
```

## Deployment Issues

### ❌ Vercel Build Fails

**Check:**
1. Run `npm run build` locally
2. Fix all TypeScript/ESLint errors
3. Verify environment variables in Vercel
4. Check build logs

### ❌ Images Not Loading

**Solution in next.config.js:**
```js
module.exports = {
images: {
domains: ['image.tmdb.org'],
},
}
```

## Performance Issues

### Slow Page Loading

**Solutions:**
1. Enable image optimization
2. Implement lazy loading
3. Use Suspense boundaries
4. Add loading skeletons
5. Cache API responses

### High Bandwidth Usage

**Solutions:**
1. Compress images
2. Use WebP format
3. Implement pagination
4. Lazy load below-fold content

## Browser Compatibility

### Safari Issues

- Test video player compatibility
- Check CSS grid/flexbox support
- Verify fetch API implementation

### Mobile Issues

- Test responsive breakpoints
- Verify touch interactions
- Check mobile menu functionality

## Getting Help

If you encounter issues not listed here:

1. **Check Console**: Look for error messages
2. **Review Logs**: Check Vercel deployment logs
3. **Search Issues**: GitHub Issues tab
4. **Create Issue**: Provide error details and screenshots
5. **Contact**: Open a discussion on GitHub

## Useful Commands

1. Clear cache:
`npm run dev -- --clean`
2. Build locally:
`npm run build`
3. Start production build:
`npm start`
4. Check for updates:
`npm outdated`
5. Update dependencies:
`npm update`

