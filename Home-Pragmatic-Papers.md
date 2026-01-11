# Intro
# Volumes
# Articles
# Dev
## Analytics
### [Google Analytics](https://analytics.google.com/) Setup

 - The site owner or admin creates an account on Google Analytics for the primary site.
#### gtag (Next component)

Create a Data Stream. This will give a Measurement ID (formatted like G-AAAAAAAAAA). You can then include a ```GoogleAnalytics``` tag from ```@next/third-parties/google``` with the Measurement ID in the RootLayout of your app.

#### Measurement Protocol

You can create a new endpoint to forward server-side generated data. This will give a new Measurement ID, Endpoint, and API Key. This can be configured through Google Tag Manager.

### [Google Tag Manager](tagmanager.google.com)

 - The site owner or admin can create containers on Google Tag Manager depending on collection setup.
#### Client-side tagging

Set up a GA4 configuration tag in TagManager using the GA Measurement ID from GoogleAnalytics. Instead of a GoogleAnalytics tag, GTM will provide gtag snippets to include in your code.

##### First steps

1. Go to tagmanager.google.com
2. In 'Accounts', click 'Create Account'.

<img width="1351" height="205" alt="image" src="https://github.com/user-attachments/assets/a2dcfe8d-d966-4473-ae7f-5132647eaab2" />

3. Add applicable info and select 'Web'

<img width="523" height="479" alt="image" src="https://github.com/user-attachments/assets/149697d2-5372-470a-bbe5-daf2305d9bdd" />

4. You will get a GTM container id and code snippets.

#### [Server-side tagging](https://developers.google.com/tag-platform/tag-manager/server-side/intro)

There are two routes to accomplish server-side tagging, but both will require you to set up a tagging server on some platform like Stape or Google Cloud:
##### Endpoint

Set up an api route (pragmaticpapers.com/analytics) to send custom/secure payloads to your tagging server. You will need to configure a route in your server code to accept POST requests. 
##### Subdomain

Set up a subdomain for the website (ex: analytics.pragmaticpapers.com). 
Take the URL from your tagging server and set it in your domain provider's A record for the subdomain.