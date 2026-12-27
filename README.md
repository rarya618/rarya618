## Hi, I'm Russal

I'm a software engineer in Sydney, 3+ years in. I do both the design and the code, and I like taking a product from a rough Figma file all the way to real people using it.

Looking for full-time engineering roles in Sydney or remote.

### [Checkpad](https://github.com/rarya618/checkpad)

A friend at GDG Sydney was venting about how painful Bevy's door check-in was, with everyone digging through email for a PDF ticket while a queue built up behind them. I flipped it around in about two hours: put one QR code at the entrance, let people type their email to check themselves in, and give organisers a live dashboard.

That first version ran 14 events across two GDG chapters with 1,040 check-ins and 461 walk-ins registered at the door. I've since rebuilt it from scratch at [checkpad.app](https://checkpad.app) so any meetup can use it (Astro for the check-in page, React for the dashboard, Firebase underneath).

### [Storia](https://github.com/rarya618/Storia)

A screenwriting app in closed beta at [storia.russal.dev](https://storia.russal.dev). You write the scene and it formats headings, action, dialogue, and transitions to industry margins as you type, without making you fight the editor. Built on React, TypeScript, and Firebase, with an Expo app in the works sharing the same core logic.

### [TrackSense](https://russal.dev/project/tracksense)

I kept having to open the Mac app just to check my Apple Music play counts, so I started building a small stats app to learn Swift. It got out of hand and turned into a full Apple Music player in SwiftUI and MusicKit, with playback synced across devices over Firebase Realtime Database, shared listening sessions with a 6-character code, and colours pulled from the album art.

I designed and shipped it solo to the App Store, though it isn't on the store right now. The iOS code is up at [tracksensefm/iOS](https://github.com/tracksensefm/iOS).

<a href="https://russal.dev/project/tracksense"><img src="images/tracksense-now-playing.webp" alt="TrackSense now-playing screen, coloured green from the album art, with playback controls and a speaker picker" height="300"></a> <a href="https://checkpad.app"><img src="images/checkpad-dashboard.webp" alt="Checkpad organiser dashboard showing 41 of 109 attendees checked in" height="300"></a>

### GDG Sydney and speaking

I help run [GDG Sydney](https://gdgsydney.com): monthly meetups, Builder Nights, workshops, and DevFest Sydney 2026 (200+ attendees).

I was the solo developer behind the chapter's software, with 850+ commits across three repos. The [website](https://github.com/gdgsydney/website) is an Astro site with live Bevy events, `/llms.txt`, and a WebMCP tool so AI agents can propose talks. Behind it, the [back office](https://github.com/gdgsydney/admin) (Next.js and Firebase) is where we review proposals, manage volunteers, send emails, and give speakers a portal to track their talks. I also built an [agent skill](https://github.com/gdgsydney/linkedin-writing-skill) the team uses to draft event posts in our voice, with a Python test suite that checks both its structure and the posts it generates.

At DevFest Melbourne 2026, I gave a talk on Firebase Realtime Database presence and how an app figures out you closed your laptop lid when a connection never says goodbye ([code](https://github.com/rarya618/firebase-presence-talk), [live demo](https://presence-talk-demo.web.app)).

### Open source

A few fixes I've had merged upstream:

- Fixed a React Native Fabric bug on iOS where changing `autoCapitalize`, `autoCorrect`, or `spellCheck` on a focused `TextInput` didn't reload the input views ([#60319](https://github.com/react/react-native/pull/60319)).
- Got the Firebase CLI's `apiv2` client to respect `NO_PROXY` for direct connections ([#11614](https://github.com/firebase/firebase-tools/pull/11614)).
- Separated Vercel CDN cache keys in Astro for paths routed through edge middleware ([#18867](https://github.com/withastro/astro/pull/18867)).

### Usually working with

TypeScript, React, Next.js, Astro, Node.js, Firebase, SwiftUI, MusicKit, Expo / React Native, Figma.

[russal.dev](https://russal.dev) · [LinkedIn](https://www.linkedin.com/in/rarya618) · [hello@russal.dev](mailto:hello@russal.dev)
