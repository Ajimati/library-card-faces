# Enrol and identify for the self-service desk

## The problem

A self-service desk recognises a registered borrower so they can check out without scanning a card. Children outgrow their enrolment photo quickly. Re-enrol under-16s once a year.

## What this does

Keeps a small on-device gallery of borrowers: enrol someone once, then ask who is this for any photo.

`FaceGallery.get(context)` gives the SQLite-backed gallery. `enroll` runs the SDK's quality and duplicate checks, and `identify` does a 1:N search with liveness gating on. A hit has to clear the match limit, otherwise it is reported as no match.

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android

## Try it

The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`. Sync Gradle in Android Studio (JDK 17). Run it on a real arm64 phone. The emulator camera is not good enough for liveness. Enrol one person from a photo, then use *Who is this?* with a different photo of them.

## FAQ

**Does it work for children?**
It works, but faces change fast between ages. Plan on re-enrolment rather than loosening the threshold.

**How many people can it hold?**
Thousands is normal. The limit is how long you will wait for a search on your slowest phone.

## More from FaceOnLive

Need the document step as well? See [idv-agent](https://github.com/faceonlive/idv-agent), an identity-verification agent from FaceOnLive that runs document, liveness and face match as one flow. More on-device and server SDKs are at https://solutions.faceonlive.si.
