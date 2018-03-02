# Androidアプリでリリース前に必要なこと

1. リリースビルドのsigning
    1. keystoreファイルの生成
    1. gradle.propertiesファイルの作成
    1. build.gradleの変更
1. facebookアプリケーションとしてのキーハッシュの登録
    1. facebook Android SDK クイックスタートへアクセスしてキーハッシュ設定

## 1. リリースビルドのsigning

### i. keystoreファイルの生成
- 生成するkeystoreファイルの場所
    - `ikinari-app/android/app` 
-  ファイル名
    - `ikinari-release-key.keystore`
- 生成コマンド
    - `keytool -genkey -v -keystore ikinari-release-key.keystore -alias ikinari-key-alias -keyalg RSA -keysize 2048 -validity 10000`

### ii. gradle.propertiesファイルの作成

- `~/.gradle/gradle.properties` というファイルがなければ作成
    - ※プロジェクトごとに用意するやり方はわかりません
    - ファイルの内容
        - ```
          IKINARI_RELEASE_STORE_FILE=ikinari-release-key.keystore
          IKINARI_RELEASE_KEY_ALIAS=ikinari-key-alias
          IKINARI_RELEASE_STORE_PASSWORD=*****
          IKINARI_RELEASE_KEY_PASSWORD=*****
          ```    
    - STORE_PASSWORDとKEY_PASSWORDはランダムな文字列にしてください
    - 私は一緒にしています

### iii. build.gradleの変更

- TODO
    - [x] build gradleの変更 @ito-p (9def50c)

参照
https://facebook.github.io/react-native/docs/signed-apk-android.html

## 2. facebookアプリケーションとしてのキーハッシュの登録

### i. facebook Android SDK クイックスタートへアクセスしてキーハッシュ設定

- https://developers.facebook.com/quickstarts/1856225814612990/?platform=android

- 本番用の「いきなりデート」を選択
- 下部の `Tell us about your Android project` を `Next`
    - ![image](https://user-images.githubusercontent.com/12583722/30732077-c4578d22-9fab-11e7-9138-3221eebdeb6c.png)
- パッケージ名について聞かれるけど「使用する」を選択
    - ![image](https://user-images.githubusercontent.com/12583722/30732106-e31eefac-9fab-11e7-91d5-30c9b7c18caa.png)
- generate release key からコマンドを抜粋
    - ![image](https://user-images.githubusercontent.com/12583722/30732155-240a03bc-9fac-11e7-8924-6e16c26f221a.png)
        - `cd ikinari-app`
        - `keytool -exportcert -alias ikinari-key-alias -keystore android/app/ikinari-release-key.keystore | openssl sha1 -binary | openssl base64`
        - すみませんaliasちょっと自信ないです。。
    - 生成された文字列を「Key Hashes」へ入力