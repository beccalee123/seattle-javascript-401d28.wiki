## How to Update a React Native App
- Over-the-Air updates send updates out, the user downloads it, and the app updates. May happen behind-the-scenes. This can be sent out as a JS bundle
- App Store updates are good to use as required, but basically recompiles and rebundles, so you're shipping 100% new code. But you have to go through the review process and waiting period

## When to use OTA
- Changes are limited to one directory
- Changes are limited to smaller components of the app (like image assets)
- You should not use OTA to make significant changes. It can get you in trouble with Apple/Google
- Patches, bug fixes, and minor improvements are appropriate to go out over OTA. Major and minor versions are NOT.

## When to use App Store
- When you've made significant changes to your app, such as what you'd see in a major or minor version
- When making changes to the native app (i.e. the iOS and android directories in your project, if you have them)
- Any time you upgrade React Native, the native project is updated, so changes must go through the app store
- Any time you add a third party package and have to run react-native-link
-_ When in doubt, go through the app store _

## Tools
- CodePush for OTA updates
- Fastlane for Native Updates
- Bitrise/CircleCI for continuous integration

## Deploy Checklist:
https://medium.com/the-react-native-log/checklist-to-deploy-react-native-to-production-47157f8f85ed

