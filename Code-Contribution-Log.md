# 조우림  

## [MM-10281] Support for Android split screen  
https://github.com/mattermost/mattermost-mobile/pull/2825  

Mattermost 앱이 안드로이드 Split mode에서 사용불가능함.  
Android Manifest 수정과 React Lifecycle 체크하여 앱 재실행 로직 추가로 해결

## [MM-13879] Add Edit profile button to RHS menu and own profile pop-over  
https://github.com/mattermost/mattermost-mobile/pull/2832  

자신의 프로필을 누를 때 바로 Edit Profile 화면으로 가지 않게 수정.  
Sidebar에 Edit Profile 버튼 추가 및 설정에서 Edit Profile 갈때, 혹은 자신 Profile에서 Edit Profile 갈때  
각 Transition 지원.  

## [MM-14105] Long-press menu cannot be dragged up when rotating device to landscape while menu is open
https://github.com/mattermost/mattermost-mobile/pull/2845

Post Long-press 메뉴가 화면 orientation 전환시 제대로 표시 안되는 문제 해결

## [MM-15303] Migrate "Preference.DeleteCategory" to Sync by default  
https://github.com/mattermost/mattermost-server/pull/10927

`Preference.DeleteCategory` Synchronization 함수로 변경

## [MM-15304] Migrate "Preference.DeleteCategoryAndName" to Sync by default  
https://github.com/mattermost/mattermost-server/pull/10940

`Preference.DeleteCategoryAndName` Synchronization 함수로 변경

# 김승현

## [MM-15795] Migrate "Session.GetSessions" to Sync by default
https://github.com/mattermost/mattermost-server/pull/11000

`Session.GetSessions` Synchronization 함수로 변경