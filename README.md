# My Capacitor App

이 프로젝트는 **Capacitor GitHub Actions 자동 APK 생성기**로 만들어졌습니다.  
Android Studio 없이 GitHub에 코드를 올리는 것만으로 안드로이드 APK 파일을 자동 빌드할 수 있습니다.

## 빌드 환경
- **패키지 ID:** `com.example.myapp`
- **버전:** `1.0.0`
- **Capacitor:** v7 (Node.js 22 / JDK 21)

## GitHub에 업로드하고 APK 받는 방법

1. GitHub에서 새 저장소(Repository)를 만듭니다.
2. 이 폴더에서 터미널을 열고 아래 명령어로 코드를 푸시합니다.

```bash
git init
git add .
git commit -m "Initial Capacitor APK setup"
git branch -M main
git remote add origin https://github.com/<본인아이디>/<저장소이름>.git
git push -u origin main
```

3. GitHub 저장소의 **Actions** 탭으로 이동합니다.
4. `Build Android APK` 워크플로우가 완료되면 클릭한 뒤, 하단 **Artifacts** 섹션에서 `my-capacitor-app-debug-apk`를 다운로드합니다.
5. 다운로드한 압축 파일 안의 `app-debug.apk`를 안드로이드 기기에 설치합니다.

> **주의 (.github 숨김 폴더 누락 방지):**  
> GitHub 웹사이트의 드래그 앤 드롭 업로드 기능을 사용할 경우, 운영체제 설정에 따라 점(`.`)으로 시작하는 `.github` 폴더가 누락될 수 있습니다. 가급적 Git CLI 또는 GitHub Desktop을 사용해 업로드하세요.
