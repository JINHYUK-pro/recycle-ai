# ♻️ AI 분리수거 도우미

Google Teachable Machine으로 학습시킨 이미지 모델을 올리면, 카메라에 비친 물건의 분리배출 방법을 화면과 음성으로 안내합니다.

- 프로그램: https://jinhyuk-pro.github.io/recycle-ai/
- 📘 학생용 설명서: https://jinhyuk-pro.github.io/recycle-ai/guide.html

## 사용 방법
1. Teachable Machine에서 **모델 내보내기 → Tensorflow.js → 다운로드**를 눌러 `.zip` 파일을 받습니다.
2. 이 사이트에 접속해 `.zip` 파일을 그대로 끌어다 놓습니다. 압축을 푼 `model.json`, `metadata.json`, `weights.bin` 3개를 한꺼번에 골라도 됩니다.
3. **📷 카메라 켜기**를 누르고 물건을 비춥니다.

## 참고
- 모델 파일은 서버로 전송되지 않고 학생 컴퓨터의 브라우저 안에서만 실행됩니다.
- 크롬 또는 엣지를 권장합니다. 카메라 권한을 '허용'해야 합니다.
- 클래스 이름에 `플라스틱`, `페트`, `캔`, `종이`, `종이팩`, `유리`, `비닐`, `스티로폼`, `일반`, `없음`/`배경` 같은 단어가 들어 있으면 안내 문구가 자동으로 연결됩니다.
