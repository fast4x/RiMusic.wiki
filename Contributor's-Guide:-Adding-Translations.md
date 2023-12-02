## Download and translation of strings.xml

1. Download the file **[app/src/main/res/values/strings.xml](https://github.com/fast4x/RiMusic/blob/master/app/src/main/res/values/strings.xml)**
  [download-strings](https://github.com/ikanakova/RiMusic/assets/38765251/361c10e2-1d54-4053-bfe7-51563d3b8327)

2. Download the app [XmlContentTranslator](https://github.com/SubtitleEdit/XmlContentTranslator).

3. Translate the file strings.xml
<img src="https://github.com/ikanakova/RiMusic/assets/38765251/3d7b22b5-27ae-43ea-acf4-bf51bcb7de51" width="50%" alt="translator">

4. Choose method I or II.

## Method I. - Fork repository and create file:

* Create the file app/src/main/res/values-XX/strings.xml

   XX is a two-letter code [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)
   
   > The language is defined by a two-letter [ISO 639-1](https://www.loc.gov/standards/iso639-2/php/code_list.php) language code, optionally followed by a two-letter [ISO 3166-1-alpha-2](https://www.iso.org/obp/ui/#iso:pub:PUB500001:en) region code (preceded by lowercase r).

[create-strings1](https://github.com/ikanakova/RiMusic/assets/38765251/c06fa944-8e94-4f72-9942-4949ea8209da)
[create-strings2](https://github.com/ikanakova/RiMusic/assets/38765251/81ec4425-4c85-4534-bc68-cf7d0f48d61e)

> [!IMPORTANT]
> To do this you need to fork the repository:

<img src="https://github.com/fast4x/RiMusic/assets/38765251/dd444d95-4bfb-492f-b24f-770227f66b99" width="50%" alt="fork">

* Copy all of the translated strings.xml file to an empty file file app/src/main/res/values-XX/strings.xml
* For a variant with emojies refer to that :

> [Localization in Android - language specific folders](https://stackoverflow.com/questions/26375272/localization-in-android-language-specific-folders)

> [android-locales](https://github.com/championswimmer/android-locales)

> [https://github.com/fast4x/RiMusic/discussions/92#discussioncomment-7728372](Discussion)


* Commit changes...

* Create pull request.


## Method II. - Feature Request and upload file:

Create a [Feature Request](https://github.com/fast4x/RiMusic/issues/new?assignees=&labels=enhancement&projects=&template=feature_request.yaml&title=%5BFeature%5D%3A+) and attach the strings.xml file to it.