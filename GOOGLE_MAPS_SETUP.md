# Google Maps API Key Setup Guide

This guide will walk you through obtaining a Google Maps API key for the location picker feature.

> 💡 **Cost Note**: Google Maps offers **$200 in FREE credits every month**. You only pay if you exceed this amount. For development and small apps, you'll likely pay **$0**. See the [Cost Information](#cost-information) section below for details.

## Step 1: Create a Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Sign in with your Google account
3. Click on the project dropdown at the top
4. Click **"New Project"**
5. Enter a project name (e.g., "Safety Connect App")
6. Click **"Create"**

## Step 2: Enable Required APIs

1. In your Google Cloud project, go to **"APIs & Services"** > **"Library"**
2. Search for and enable the following APIs:
   - **Maps JavaScript API** (for interactive maps)
   - **Geocoding API** (for converting coordinates to addresses)
   - **Places API** (optional, for location search - if you want to add search functionality later)

3. Click on each API and click **"Enable"**

## Step 3: Create an API Key

1. Go to **"APIs & Services"** > **"Credentials"**
2. Click **"+ CREATE CREDENTIALS"** at the top
3. Select **"API key"**
4. Your API key will be created and displayed
5. **Copy the API key** - you'll need it in the next step

## Step 4: Secure Your API Key (Important!)

To prevent unauthorized use and control costs:

1. Click on your newly created API key to edit it
2. Under **"API restrictions"**, select **"Restrict key"**
3. Choose the APIs you enabled:
   - Maps JavaScript API
   - Geocoding API
   - Places API (if enabled)
4. Under **"Application restrictions"**, choose one:
   - **HTTP referrers (web sites)** - for web deployment
     - You can add **multiple referrers** (one per line):
       - For local development: 
         - `http://localhost:*`
         - `http://127.0.0.1:*`
       - For EC2 server (if no domain yet):
         - `http://YOUR_EC2_PUBLIC_IP:*` (replace with your actual IP, e.g., `http://54.123.45.67:*`)
         - `https://YOUR_EC2_PUBLIC_IP:*` (if using HTTPS/SSL)
       - For production domain (when you have one):
         - `https://yourdomain.com/*`
         - `https://www.yourdomain.com/*`
     - **Example** (you can add all of these at once):
       ```
       http://localhost:*
       http://127.0.0.1:*
       http://54.123.45.67:*
       https://54.123.45.67:*
       https://yourdomain.com/*
       ```
   - **Android apps** - for Android app
     - Add your package name: `com.safetyconnect.app`
   - **iOS apps** - for iOS app
     - Add your bundle identifier: `com.safetyconnect.app`
5. Click **"Save"**

## Step 5: Add API Key to Your Project

### Option A: Using .env file (Recommended for Development)

1. Create a `.env` file in the root of your project (if it doesn't exist)
2. Add your API key:
   ```
   EXPO_PUBLIC_GOOGLE_MAPS_API_KEY=your_actual_api_key_here
   ```
3. Make sure `.env` is in your `.gitignore` file (to keep it secret)

### Option B: Using app.config.js (For Production)

1. Open `app.config.js`
2. Add the API key to the `extra` section:
   ```javascript
   extra: {
     EXPO_PUBLIC_SUPABASE_URL: process.env.EXPO_PUBLIC_SUPABASE_URL,
     EXPO_PUBLIC_SUPABASE_ANON_KEY: process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY,
     EXPO_PUBLIC_GOOGLE_MAPS_API_KEY: process.env.EXPO_PUBLIC_GOOGLE_MAPS_API_KEY,
     // ... other keys
   },
   ```

### Option C: Direct Environment Variable

For local development, you can set it directly:
- **Windows (PowerShell):**
  ```powershell
  $env:EXPO_PUBLIC_GOOGLE_MAPS_API_KEY="your_api_key_here"
  ```
- **Windows (CMD):**
  ```cmd
  set EXPO_PUBLIC_GOOGLE_MAPS_API_KEY=your_api_key_here
  ```
- **macOS/Linux:**
  ```bash
  export EXPO_PUBLIC_GOOGLE_MAPS_API_KEY=your_api_key_here
  ```

## Step 6: Restart Your Development Server

After adding the API key, restart your Expo development server:
```bash
npm run dev
```

## Step 7: Verify It's Working

1. Open the app and go to session creation
2. Click "Pick Location on Map"
3. You should see an interactive Google Map
4. If you see an error, check:
   - API key is correctly set
   - Required APIs are enabled
   - API key restrictions allow your app/domain

## Cost Information

### 🎉 **FREE TIER - $200 Monthly Credit (NOT a fee!)**

**Important**: Google gives you **$200 in FREE credits every month**. This is NOT a monthly charge - it's free money to use!

- **You pay $0** if your usage stays under $200/month
- **You only pay** if you exceed $200 in a month
- For development and small apps, you'll likely **never exceed** this

### Pricing Breakdown:

- **Maps JavaScript API**: $7 per 1,000 map loads
- **Geocoding API**: $5 per 1,000 requests
- **Places API**: Varies by request type

### What $200 Credit Covers:

With $200 free credit, you can get approximately:
- **~28,500 map loads** per month (Maps JavaScript API)
- **~40,000 geocoding requests** per month (Geocoding API)
- Or a combination of both

### For Development:

- **Testing**: Each map load = ~$0.007 (less than 1 cent)
- **Development usage**: Typically 100-1,000 requests/month
- **Cost**: $0 (well within free tier)
- **You won't pay anything** during development

### When You Might Pay:

- Only if you exceed $200/month in usage
- For a small app: unlikely to happen
- For a large production app with millions of users: possible
- Google will notify you before you exceed the free tier

### Setting Up Billing Alerts:

1. Go to Google Cloud Console → Billing
2. Set up budget alerts (e.g., alert at $50, $100, $150)
3. This way you'll know if you're approaching the limit

### Bottom Line:

✅ **For development**: You'll pay **$0** - completely free  
✅ **For small apps**: You'll pay **$0** - free tier covers it  
✅ **For production**: Monitor usage, but likely still **$0**  
⚠️ **Only pay** if you have very high traffic (millions of requests)

**You do NOT need to pay $200/month - that's the free credit amount!**

## Troubleshooting

### "This page can't load Google Maps correctly"
- Check that Maps JavaScript API is enabled
- Verify API key restrictions allow your domain/app/IP address
- Ensure API key is correctly set in environment variables
- **If using EC2 IP**: Make sure you added both `http://` and `https://` versions if you use both protocols
- **If using localhost**: Verify `http://localhost:*` and `http://127.0.0.1:*` are both added

### "RefererNotAllowedMapError" or "Referer restriction error"
- This means your current URL/IP isn't in the allowed referrers list
- Add your current URL/IP to the HTTP referrers list in Google Cloud Console
- For EC2: Add both `http://YOUR_IP:*` and `https://YOUR_IP:*` if you use both
- Make sure there are no typos in the IP address or domain

### "Geocoding API error"
- Check that Geocoding API is enabled
- Verify API key has access to Geocoding API

### API key not working
- Make sure you're using `EXPO_PUBLIC_` prefix (required for Expo)
- Restart your development server after adding the key
- Check that the key is not restricted in a way that blocks your app

## Security Best Practices

1. **Never commit API keys to version control**
   - Add `.env` to `.gitignore`
   - Use environment variables for production

2. **Restrict your API key**
   - Always set API restrictions
   - Set application restrictions (domain/package name)

3. **Monitor usage**
   - Set up billing alerts in Google Cloud Console
   - Review API usage regularly

4. **Rotate keys if compromised**
   - If a key is exposed, delete it and create a new one

## Need Help?

- [Google Maps Platform Documentation](https://developers.google.com/maps/documentation)
- [Google Cloud Console](https://console.cloud.google.com/)
- [Expo Environment Variables](https://docs.expo.dev/guides/environment-variables/)

