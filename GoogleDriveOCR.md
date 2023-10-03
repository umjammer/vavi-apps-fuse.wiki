# OCR by Google Drive

![image](https://lh3.googleusercontent.com/DL43CUwdVUxcapjvJPfP96-1Evc1q40d9XI9xXXJT2mP9fk8c9hOal1tjWed1wE9-o2XILszB749Ten0TzPkey6BVg_ok-AwqWGKpprI6BZ2zwIC_ZM1Em8hcigCJIPyw_pYZeYKug=w2400)

## Automation OCR Process

 * upload a image to Google Drive
    * using [googledrivefs](https://github.com/umjammer/vavi-apps-fuse/blob/c4d802993ad906520069510b9371a79c9f6780a0/src/test/java/GoogleOCR.java#L62-L64)

 * export the image as a GDocs (OCR)
    * using googledrivefs [GoogleDriveCopyOption](https://github.com/umjammer/vavi-apps-fuse/blob/c4d802993ad906520069510b9371a79c9f6780a0/src/test/java/GoogleOCR.java#L128)

 * extract plain text from the GDocs
    * [reference](https://stackoverflow.com/questions/5671988/how-to-extract-just-plain-text-from-doc-docx-files)
    * [xml to plain text](https://github.com/umjammer/vavi-apps-fuse/blob/c4d802993ad906520069510b9371a79c9f6780a0/src/test/java/GoogleOCR.java#L150-L165)

## Program

https://github.com/umjammer/vavi-apps-fuse/blob/master/vavi-nio-file-sandbox/src/test/java/GoogleOCR.java

## Result 2020-03-11

[例のチェッカー](https://github.com/umjammer/vavi-speech/blob/master/src/test/java/SudachiTest.java)で校正してみる。
極めて精度が良い。数年前とは別物になっている。500ページに渡り文字化けした記号の羅列が一つもなかった。後は、

 * 名字などの固有名詞
 * 常用漢字以外 (まぁしゃーなし)
 * わからなかったところを適当に正しい文に無理やり直しているところがある、これ校正に引っかからなくなるので問題
 * ルビ (人間でも厳しいこの解像度でできるようになったら凄い、こここそ予測変換の出番じゃなかろうか)

サンプルが時代物だったので少々難敵だったかも。現代文オンリーならすごい精度なんじゃなかろうか？

![result](https://lh3.googleusercontent.com/LDuX11nX_Blm6g_ROpMnoWG_6cOnt8B8Knyn2v1zi0gjkUgFgKP-ABbbBceo4fe3YbUh6HvJObBGWcl8F1yGFYmaZrtzbWO_jtUsBB7Do_JVYxXUBGmfz3IMLOdrpbfliUvRY0bxLg=w2400)