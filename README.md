# pesbook

## Laboratory Discussion

### Integrating widgets across screens

The app is divided into screens under `lib/screens/` and reusable widgets under
`lib/widgets/`. `HomeScreen` owns the bottom navigation and displays the
newsfeed, notifications, or profile screen in an `IndexedStack`. Keeping the
screens in the stack preserves their state when switching tabs.

`PostCard` is shared by `NewsfeedScreen` and the profile's Posts tab. Its
constructor accepts the author, text, avatar, optional post image, and like
count, so each screen can supply different post data without duplicating the
card layout. `CustomInfo` is used by `NotificationScreen` for each notification
row, while `CustomButton` provides the Follow and Message actions on the
profile. `CustomText` and `AppAvatar`/`AppImage` keep common text and image
presentation consistent.

The profile uses a `TabBar` and `TabBarView` for Posts, About, and Photos. The
Photos tab uses `GridView.builder` to lay out images in a responsive grid.
Profile details such as the name, avatar, and follower counts are kept in
`lib/constants.dart` so they can be updated in one place.

### Challenges and solutions

- **Reusing a post in multiple places:** The original feed card was tied to the
  newsfeed. It was moved into `lib/widgets/post_card.dart` and made configurable
  through constructor parameters. This lets the feed and profile use the same
  layout with different post data.
- **Handling different image sources:** Feed posts and notification rows may
  use local assets or HTTP(S) URLs. `AppImage` detects the source type, and
  displays a fallback for an empty source or an image-loading error. The image
  paths used by the app are registered through the `assets/images/` entry in
  `pubspec.yaml`.
- **Keeping the profile layout from overflowing:** The cover and overlapping
  avatar use a `Stack`; profile details and tab content use constrained
  `Column`, `Expanded`, and scrollable widgets. The Photos tab uses
  `GridView.builder` rather than positioning images manually.
- **Maintaining screen state during navigation:** Rebuilding each screen on
  every tab change could reset its state. `IndexedStack` keeps the three
  screens mounted while the selected navigation index changes.

