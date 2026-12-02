# Unbounded · DYHTG 2025

Unbounded helps groups find something to do together in Glasgow. Tell it what
you want to do, your budget per person, and your group size to get activity
picks. Turn a pick into an event or browse games for a night in. Built in
Flutter for the DYHTG 2025 hackathon.

| Discover | Events | Games |
| --- | --- | --- |
| <a href="docs/media/discover.jpg"><img src="docs/media/discover.jpg" width="216" alt="Unbounded Discover tab showing activity recommendations and a personalization prompt"></a> | <a href="docs/media/event.jpg"><img src="docs/media/event.jpg" width="216" alt="Unbounded event page showing a Glasgow Botanic Gardens meetup with its date, description and linked activity"></a> | <a href="docs/media/games.jpg"><img src="docs/media/games.jpg" width="216" alt="Unbounded Games tab showing recommendations with player counts and durations"></a> |
| Match ideas to your plans. | See what’s planned and join in. | Pick a game by group size and play time. |

Screenshots were taken on an iPhone 18 Pro simulator using a local demo dataset.
The cropped glasshouse photo is by [GeeDave on Wikimedia
Commons](https://commons.wikimedia.org/wiki/File:Inside_Kibble_Palace_Glasshouse.JPG)
under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).

## Run locally

The project targets the Flutter toolchain from the hackathon with Dart 3.9.x.
Generate the Dart sources and point the app at a development Supabase project
with the activity, event, and user tables and anonymous sign-in enabled. The
app also initializes Firebase for notifications.

The current Flutter SDK requires compatibility changes for Ionicons and
Cupertino transitions. The iOS 27 SDK also requires
[UIScene migration](https://docs.flutter.dev/release/breaking-changes/uiscenedelegate).
Before generating, make sure the casing of
`lib/modules/Events` matches the lowercase `modules/events` imports.

```sh
flutter pub get
dart run build_runner build
flutter run -d <device-id> \
  --dart-define=BACKEND_URL=https://your-project.supabase.co \
  --dart-define=SUPABASE_TOKEN=your-public-client-key
```
