To use authorized methods you will need to get cookie. You can find it on https://steamcommunity.com/, its value of `steamLoginSecure`
Or you can try to get it with code. You will need [steam-session](https://github.com/DoctorMcKay/node-steam-session) and [steam-totp](https://github.com/DoctorMcKay/node-steam-totp) (for 2FA)

```typescript
const getCookie = async ({ accountName, password, shareSecret }) => {
  return new Promise(async (res, rej) => {
    try {
      const session = new SteamSession.LoginSession(SteamSession.EAuthTokenPlatformType.MobileApp);
      session.on('authenticated', async () => {
        const cookies = await session.getWebCookies();
        res(cookies[0])
      });

      session.on('timeout', () => {
        rej('This login attempt has timed out.');
      });

      session.on('error', (err) => {
        // This should ordinarily not happen. This only happens in case there's some kind of unexpected error while
        // polling, e.g. the network connection goes down or Steam chokes on something.
        rej(`ERROR: This login attempt has failed! ${err.message}`)
      });
      const startResult = await session.startWithCredentials({accountName, password});
      if (startResult.actionRequired) {
        // Some Steam Guard action is required. We only care about email and device codes; in theory an
        // EmailConfirmation and/or DeviceConfirmation action could be possible, but we're just going to ignore those.
        // If the user does receive a confirmation and accepts it, LoginSession will detect and handle that automatically.
        // The only consequence of ignoring it here is that we don't print a message to the user indicating that they
        // could accept an email or device confirmation.

        const codeActionTypes = [SteamSession.EAuthSessionGuardType.EmailCode, SteamSession.EAuthSessionGuardType.DeviceCode];
        const codeAction = startResult.validActions.find(action => codeActionTypes.includes(action.type));
        if (codeAction) {
          const steamguard = SteamTotp.getAuthCode(shareSecret)
          await session.submitSteamGuardCode(steamguard);
        }
      }
    } catch (err) {
      console.log(`Error in getCookie func: ${err}`)
    }
  })
}
```