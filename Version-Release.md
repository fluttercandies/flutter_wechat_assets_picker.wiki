# Purpose
This page lists, in details, the operations required to release a new `flutter_wechat_assets_picker` plugin version.

# Instructions
1. Commit the version update (`pubspec.yaml`) and change log (`CHANGELOG.md`) according to the format. See [example](https://github.com/fluttercandies/flutter_wechat_assets_picker/commit/20d8cf46a6afba4d4bdfba4aafddee67f3713b4c).
2. Goto the [releases page](https://github.com/fluttercandies/flutter_wechat_assets_picker/releases).
3. Click on `Draft a new release`.
4. Click `Choose a tag`, enter the tag name (e.g.: v.6.2.4) and click create a new tag:<br>
[[images/choose-tag.png|Use Choose a tag button]]

5. Click `Auto-generate release notes`:<br>
[[images/auto-generate.png|Mark Auto-generate release notes]]

6. If all major commit are made by PRs, use auto generate and delete contributors adding desc. If not all commits are made by PRs, copy the raw content from the `CHANGELOG.md` file.
7. Check the review tab:<br>
[[images/preview-tab.png|Review Tab]]
	
8. From the target menu, select the version commit; Usually it's the latest, but keep this step as usual for safety:<br>
[[images/select-commit.png|Select version commit]]

9. If version is pre-release (x.y.z-dev.a), check this:<br>
[[images/pre-release.png|Mark if pre release]]

10. Hit `Publish release`:<br>
[[images/commit-release.png|Publis release]]
