To exercise the payment process in development, you'll need to do the following:

1. Confirm the presence of these ENV's in `.env.development` (Create the file in the root of the application if it doesn't already exist.):
    - SHF_HIPS_PUBLIC_KEY_DEV = 'public_ragWrGp9VigMWpcxxpRUXgtT'
    - SHF_HIPS_PRIVATE_KEY_DEV = (get value from any team member)
    - SHF_HIPS_URL    = 'https://api.hips.com/v1/'
    - SHF_HIPS_JS_CDN = 'https://cdn.hips.com/js/v1/hips.js' 
2. Install and run `ngrok` - https://github.com/AgileVentures/shf-project/wiki/Run-web-hook(s)-in-development
3. Add ENV variables in `.env.development` for ngrok as described in the above link.
4. For payment (credit card) processing, use:
    - CC number:  `4111111111111111`
    - Expires: `02/20`
    - CVV: `123`