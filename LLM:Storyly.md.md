Please read this documentation entirely before working on anything Storyly related in LLM or LLD.

## Table of contents
- [Terminology](#terminology)
- [🛠 The Storyly debug screen](#---the-storyly-debug-screen)
- [👀 How to: visualize in Ledger Live a *Storyly instance* that is not integrated yet](#---how-to--visualize-in-ledger-live-a--storyly-instance--that-is-not-integrated-yet)
- [➕ How to: integrate a new *Storyly instance* in Ledger Live](#--how-to--integrate-a-new--storyly-instance--in-ledger-live)
- [🔧🧑‍🔬 How to: modify an existing *Storyly instance* & visualize the changes in LL without impacting production](#--------how-to--modify-an-existing--storyly-instance----visualize-the-changes-in-ll-without-impacting-production)
  * [These will be the steps to follow:](#these-will-be-the-steps-to-follow-)
- [🌎 How to: localize stories](#---how-to--localize-stories)
  * [How does it work?](#how-does-it-work-)
  * [Steps to localize a *story group*](#steps-to-localize-a--story-group-)

## Terminology

The core concepts of Storyly are defined [here](https://integration.storyly.io/getting-started/core-concepts.html), please read this before working on anything Storyly related. It is crucial to understand the terminology:
- [*stories*](https://integration.storyly.io/getting-started/core-concepts.html#stories)
- [*story groups*](https://integration.storyly.io/getting-started/core-concepts.html#story-groups)
- [*Storyly instances*](https://integration.storyly.io/getting-started/core-concepts.html#instances)

## 🛠 The Storyly debug screen

This screen is essential for testing the integration of *Storyly instances* in Ledger Live mobile:
- To test [new *Storyly instances* without modifying any source code or Firebase remote configuration](https://github.com/LedgerHQ/ledger-live/wiki/LLM:Storyly.md#-visualizing-in-ledger-live-a-storyly-instance-that-is-not-integrated-yet)
- To test the [localization of *Storyly instances*](https://github.com/LedgerHQ/ledger-live/wiki/LLM:Storyly.md#-localization-of-stories)
- [To enable "test mode" for a given *Storyly instance* and see "in testing" *story groups* in their Ledger Live context before you push them to production.](https://github.com/LedgerHQ/ledger-live/wiki/LLM:Storyly.md#-modifying-an-existing-storyly-instance--visualising-the-changes-in-ll-without-impacting-production)



**Access to the Storyly debug screen:**
1. open LLM
2. go to settings
3. press "Powered by Ledger" (at the bottom), 7 times quickly
4. go to debug settings > mock and test > debug storyly

<img src="https://user-images.githubusercontent.com/91890529/200538932-a52d35cb-7f9f-45f7-ae4f-04f31e2251d5.png" width="350px"/>
<img src="https://user-images.githubusercontent.com/91890529/200538980-e3c44205-1585-45a8-bd82-67deb25a08c9.png" width="350px"/>

## 👀 How to: visualize in Ledger Live a *Storyly instance* that is not integrated yet

[In the Storyly debug screen of LLM](https://github.com/LedgerHQ/ledger-live/wiki/LLM:Storyly.md#-the-storyly-debug-screen), you have the ability to change the token of any story that is already integrated in LL and visualize it directly.

If copy pasting is too difficult (:trollface:), you can also tap the QR button and scan the QR code that will be displayed next to the *Storyly instance* in https://dashboard.storyly.io/settings/app

> In the debug screen, tap here
> <img src="https://user-images.githubusercontent.com/91890529/200542308-f2b119b9-4fed-493d-8191-ce2aa6ff24e8.png" width="300" />

> In dashboard.storyly.io/settings/app click here
> <img width="400" alt="Screenshot 2022-11-08 at 11 29 56" src="https://user-images.githubusercontent.com/91890529/200541669-64c290e9-43f2-4b1d-98f8-6c1ccca6d09b.png">


The *Storyly instance* will appear below, and wherever that *Storyly instance* is integrated in the app, the instance will also be replaced so it can be visualized in the real in-app context.

## ➕ How to: integrate a new *Storyly instance* in Ledger Live

1. Create a new *Storyly instance* on the Storyly dashboard
2. In the `defaultFeatures.ts` file, add an entry for this new story in `storyly.params.stories.yourStoryIdentifier`, containing the token of the *Storyly instance* in `storyly.params.stories.yourStoryIdentifier.token`
   > <img width="450" alt="Screenshot 2022-11-07 at 19 01 57" src="https://user-images.githubusercontent.com/91890529/200382317-5d9d1dcb-f5ce-47ea-8d93-d5c9bcc41523.png">
4. Add `yourStoryIdentifier` in the enum `StorylyInstanceID`
5. Use the `StorylyStories` component, use `"yourStoryIdentifier"` for the `instanceID` prop, this ID will be used to retrieve the *Storyly instance* token from the remote configuration (from the feature flag).

## 🔧🧑‍🔬 How to: modify an existing *Storyly instance* & visualize the changes in LL without impacting production

⚠️⚠️⚠️ **If you need to modify a story that is already live, proceed with care as all changes on a *Storyly instance* will go live right away if they are not done in a *story group* that is disabled or that is a "testing" group.** ⚠️⚠️⚠️

So it's actually not possible for now to modify an existing *story group* in staging and then push to prod. Instead, **the strategy is to create a new *story group*, test it, and then archive the one you are replacing**.

### These will be the steps to follow:

1. Duplicate the *story group* you want to modify, or create a new one, and **click "Save as test mode" (very important)** (if you choose to duplicate, it will first be a deactivated group)
2. Make the changes on the *story group*
3. [Open the Storyly debug menu](https://github.com/LedgerHQ/ledger-live/wiki/LLM:Storyly.md#-the-storyly-debug-screen)
4. There you see all the *Storyly instances* integrated in LLM, and you can toggle testing mode for each, which will make "testing groups" visible
5. If you are happy with the changes, you can disable the "testing" mode of this *story group* on the Storyly dashboard and it will become instantly visible to users.
6. Archive the *story group* that you are replacing.

## 🌎 How to: localize stories

In order to have localized stories, we are using the segmentation feature of Storyly, for lack of a better solution.
 
### How does it work?
 
Each *story group* on Storyly has segments. When Ledger Live loads a *Storyly instance*, it specifies the segments to target.
- If LL is in English, when loading a given *Storyly instance*, it will only show the *story groups* of that instance that have the **`lang_en`** segment.
- If LL is in French or another language (other than English), it will first try to load the *story groups* of that instance that have the **`lang_fr`** segment.
  - If there are no *story groups* with the `lang_fr`, it will fallback to loading the *Storyly instance* with the `lang_en` segment.
  - If there is at least one *story group* with the segment `lang_fr`, it will display it, and not display the `lang_en` *story groups*.
- ⚠️ ***Story groups* that have no `lang_xy`segment will never be displayed**.
  
### Steps to localize a *story group*

1. create your *story group* in English, with the original content, and add the segment `lang_en`
7. duplicate that *story group* (or create a new one), in the same *Storyly instance*. Add the localized content, and add the segment `lang_xy`, where `xy` is one of the [locales specified here](https://github.com/LedgerHQ/ledger-live/blob/658303322b767f5ed3821def8384b5342ab03089/apps/ledger-live-mobile/src/languages.ts#L7)
  
