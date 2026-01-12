# WhatsApp Business API Setup Guide

Complete step-by-step guide to set up WhatsApp Business API for invitations and notifications.

## Overview

WhatsApp Business API (Meta) allows you to send WhatsApp messages programmatically. This guide will help you set it up for:
- **Invitations**: Sending invitation links to people who don't have the app
- **Notifications**: Location sharing, emergency alerts, and session notifications

## Prerequisites

1. **Facebook Business Account** (free)
2. **WhatsApp Business Account** (free)
3. **Meta Business Manager** access
4. **Verified Business** (may be required for production)

## Step 1: Create Facebook Business Account

1. Go to [business.facebook.com](https://business.facebook.com)
2. Click **"Create Account"**
3. Enter your business details:
   - Business name
   - Your name
   - Business email
4. Verify your email address
5. Complete the setup wizard

## Step 2: Set Up WhatsApp Business Account

1. In **Meta Business Manager**, go to **Business Settings**
2. Navigate to **WhatsApp Accounts** (under "Accounts")
3. Click **"Add"** → **"Create WhatsApp Business Account"**
4. Enter your business information:
   - Business name
   - Category
   - Description
5. Accept the terms and conditions
6. Your WhatsApp Business Account is created

## Step 3: Get a Phone Number

You have two options:

### Option A: Use Meta's Test Number (Free, for Testing)

1. In **WhatsApp Manager**, go to **API Setup**
2. You'll see a test number (format: `+1 415 555 1234`)
3. This number works immediately for testing
4. **Limitation**: Can only send to verified test numbers (up to 5)

### Option B: Request a Production Number (For Production)

1. In **WhatsApp Manager**, go to **Phone Numbers**
2. Click **"Add Phone Number"**
3. Choose your country
4. Select a phone number
5. Complete verification:
   - Verify via SMS or call
   - Enter verification code
6. Your number is ready (may take 24-48 hours for approval)

## Step 4: Create a Meta App

1. Go to [developers.facebook.com](https://developers.facebook.com)
2. Click **"My Apps"** → **"Create App"**
3. Select **"Business"** as app type
4. Fill in app details:
   - App name: "Safety Connect" (or your app name)
   - Contact email
   - Business account (select your business)
5. Click **"Create App"**

## Step 5: Add WhatsApp Product

1. In your app dashboard, find **"WhatsApp"** in the products list
2. Click **"Set Up"** on WhatsApp
3. Select your **WhatsApp Business Account** (created in Step 2)
4. Click **"Continue"**

## Step 6: Get API Credentials

### Get Access Token

1. In **WhatsApp Manager**, go to **API Setup**
2. You'll see your credentials:
   - **Phone Number ID**: `123456789012345`
   - **WhatsApp Business Account ID**: `123456789012345`
3. Scroll down to **"Temporary access token"**
4. Click **"Copy"** to copy the token
   - ⚠️ **Note**: This token expires in 24 hours (for production, you'll need a permanent token)

### Get Permanent Access Token (For Production)

1. In **Meta Business Manager**, go to **System Users**
2. Click **"Add"** → **"Create New System User"**
3. Enter name: "WhatsApp API User"
4. Click **"Create System User"**
5. Click **"Assign Assets"**
6. Select:
   - Your **WhatsApp Business Account**
   - Your **Meta App**
7. Assign permissions:
   - `whatsapp_business_messaging`
   - `whatsapp_business_management`
8. Click **"Save Changes"**
9. Click **"Generate New Token"**
10. Select your app
11. Select permissions:
    - `whatsapp_business_messaging`
    - `whatsapp_business_management`
12. Click **"Generate Token"**
13. **Copy the token immediately** (you won't see it again!)
14. Click **"Done"**

