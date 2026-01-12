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

## Step 7: Configure for Invitations (Supabase Edge Function)

1. Go to **Supabase Dashboard** → Your Project
2. Navigate to **Edge Functions** → **Settings** (or **Secrets**)
3. Add these secrets:

### For Same Credentials (Simpler):
```
WHATSAPP_BUSINESS_API_TOKEN=your_permanent_access_token_here
WHATSAPP_BUSINESS_PHONE_NUMBER_ID=your_phone_number_id_here
```

### For Separate Invitation Credentials:
```
WHATSAPP_INVITATION_API_TOKEN=your_permanent_access_token_here
WHATSAPP_INVITATION_PHONE_NUMBER_ID=your_phone_number_id_here
```

4. Click **"Save"** or **"Add"**

## Step 8: Configure for Notifications (Client App)

1. Open your project's `.env` file
2. Add these variables:

### For Same Credentials (Simpler):
```env
EXPO_PUBLIC_WHATSAPP_BUSINESS_API_TOKEN=your_permanent_access_token_here
EXPO_PUBLIC_WHATSAPP_BUSINESS_PHONE_NUMBER_ID=your_phone_number_id_here
```

### For Separate Notification Credentials:
```env
EXPO_PUBLIC_WHATSAPP_NOTIFICATION_API_TOKEN=your_permanent_access_token_here
EXPO_PUBLIC_WHATSAPP_NOTIFICATION_PHONE_NUMBER_ID=your_phone_number_id_here
```

3. **Restart your development server** after adding these variables

## Step 9: Test Your Setup

### Test Invitations

1. Open your app
2. Go to **Add Trusted Contact** or **Invite Connection**
3. Enter invitee details:
   - Name
   - Email
   - **Phone number** (required)
   - Relationship
4. Click **"Send Invitation"**
5. Check **Supabase Edge Function logs**:
   - Go to Supabase Dashboard → Edge Functions → Logs
   - Look for `send-invitation` function
   - Should see: `✅ WhatsApp sent successfully via Meta Business API`
6. Check the recipient's WhatsApp - they should receive the invitation message

### Test Notifications

1. Create a safety session with location sharing enabled
2. Select trusted contacts
3. Start the session
4. Check the recipient's WhatsApp - they should receive location sharing notification
5. Check app logs for success messages

## Step 10: Verify Phone Numbers (For Production)

To send messages to any phone number (not just test numbers):

1. In **WhatsApp Manager**, go to **API Setup**
2. Scroll to **"To"** section
3. Click **"Manage phone number list"**
4. For testing, add up to 5 phone numbers
5. For production, you need:
   - **Business Verification** (may take 1-2 weeks)
   - **App Review** (if using certain features)

## Important Notes

### Access Token Expiration

- **Temporary tokens**: Expire in 24 hours (for testing)
- **Permanent tokens**: Don't expire but can be revoked
- **Best practice**: Use permanent tokens for production

### Rate Limits

- **Free tier**: 1,000 conversations/month
- **Paid tier**: Based on conversation pricing
- Check your limits in WhatsApp Manager → **Billing**

### Message Templates (For Production)

For production, you may need to create message templates:
1. Go to **WhatsApp Manager** → **Message Templates**
2. Create templates for:
   - Invitation messages
   - Location sharing notifications
   - Emergency alerts
3. Submit for approval (usually 24-48 hours)

### Testing vs Production

- **Testing**: Use test number, temporary token, verified test recipients
- **Production**: Use production number, permanent token, any recipient (after verification)

## Troubleshooting

### "Invalid access token" Error

- Token may have expired (if using temporary token)
- Regenerate token in Meta Business Manager
- Update secrets in Supabase and `.env` file

### "Phone number not verified" Error

- Add recipient's phone number to test list in WhatsApp Manager
- For production, complete business verification

### Messages Not Sending

1. Check access token is valid
2. Check phone number ID is correct
3. Verify recipient is in test list (for testing)
4. Check Edge Function logs for detailed errors
5. Verify API permissions are set correctly

### "Rate limit exceeded" Error

- You've hit your monthly conversation limit
- Check usage in WhatsApp Manager → Billing
- Upgrade plan if needed

## Cost Information

### Free Tier
- **1,000 conversations/month** free
- Each conversation = 24-hour window of messages
- Perfect for testing and small apps

### Paid Tier
- **$0.005 - $0.09 per conversation** (varies by country)
- Conversation = 24-hour window of messages
- Unlimited messages within conversation window

### Example Costs
- **100 conversations/month**: $0.50 - $9.00
- **1,000 conversations/month**: $5.00 - $90.00
- **10,000 conversations/month**: $50.00 - $900.00

## Security Best Practices

1. **Never commit tokens to git** - Use environment variables
2. **Use permanent tokens** - Store securely
3. **Rotate tokens periodically** - For security
4. **Use separate tokens** - For different environments (dev/prod)
5. **Monitor usage** - Set up alerts for unusual activity

## Next Steps

1. ✅ Complete Steps 1-8 above
2. ✅ Test with your own phone number first
3. ✅ Add test recipients (up to 5)
4. ✅ Test invitation flow
5. ✅ Test notification flow
6. ✅ For production: Complete business verification
7. ✅ For production: Create message templates
8. ✅ Monitor usage and costs

## Quick Reference

### Where to Find Credentials

- **Phone Number ID**: WhatsApp Manager → API Setup
- **Access Token**: Meta Business Manager → System Users → Generate Token
- **Business Account ID**: WhatsApp Manager → Settings

### Environment Variables Summary

**Supabase Secrets (Invitations):**
```
WHATSAPP_BUSINESS_API_TOKEN=EAABwzLix...
WHATSAPP_BUSINESS_PHONE_NUMBER_ID=123456789012345
```

**Client .env (Notifications):**
```
EXPO_PUBLIC_WHATSAPP_BUSINESS_API_TOKEN=EAABwzLix...
EXPO_PUBLIC_WHATSAPP_BUSINESS_PHONE_NUMBER_ID=123456789012345
```

## Support Resources

- **Meta Business Help**: [business.facebook.com/help](https://business.facebook.com/help)
- **WhatsApp Business API Docs**: [developers.facebook.com/docs/whatsapp](https://developers.facebook.com/docs/whatsapp)
- **API Reference**: [developers.facebook.com/docs/whatsapp/cloud-api](https://developers.facebook.com/docs/whatsapp/cloud-api)

---

**Ready to start?** Begin with Step 1 and work through each step. Take your time, and test thoroughly before going to production!
