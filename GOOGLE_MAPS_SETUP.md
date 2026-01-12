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

