To connect with the injected snap, add the [@polkagate/extension-dapp](https://www.npmjs.com/package/@polkagate/extension-dapp) package to your dapp. Then, use `web3Enable('your-app-name')` to fetch the injected extensions, including polkagate snap. Afterward, you can access your snap account(s) by calling `web3Accounts()`. 
Below, you can find simple code illustrating these processes: 



`import { web3Accounts, web3Enable } from '@polkagate/extension-dapp';`

`export const POLKAMASK_ACCOUNT_META_SOURCE = 'polkamask';`

`web3Enable('your-dapp-name').then((ext) => {`
  `console.log('All injected extensions:', ext);`
`});`

`web3Accounts().then((accounts) => {`
  `const polkamaskAccount = accounts.find((account) => account.meta.source === POLKAMASK_ACCOUNT_META_SOURCE);`
  `console.info('Polkamask account:', polkamaskAccount);`
`});`

This integration allows your dapp to interact seamlessly with the polkagate snap through the injected information within the window.
These are familiar calls if you've worked with other existing Polkadot ecosystem extensions. The rest remains the same.