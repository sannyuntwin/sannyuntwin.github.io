### Desk Notes: Identity Checks, Day to Day

I build KYC onboarding and use FaceOnLive every working day. This page is my notebook.

### What I run
A user sends a selfie and a photo of an ID. FaceOnLive reads the document, checks liveness, matches the face to the portrait, and runs AML, PEP and sanctions screening. I call it through the API and the SDK in web and mobile builds.

### What it reads
Passports, national IDs, driver licences and residence permits.

### Where it slips
- Very old documents
- Glare and cropped photos
- Poor lighting
- Identical twins

Because of this, manual review stays in the loop. I would not remove it.

### Habits
I tell users to face the light, step away from windows and lay the ID flat. Better capture saves me more time than any setting I change.

### Right now
Tuning the capture screens and writing down odd cases for the review queue.

FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=sannyuntwin)