# 3D DIGITAL GRAPHICS - 04

정적 HTML 아카이브입니다. 별도 설치나 빌드 없이 `index.html`을 열어 확인할 수 있습니다.

## 구성

```text
index.html
posters/
  01.png ... 06.png
  07.jpeg
  08.png ... 16.png
```

포스터 이미지 16장은 `사이트 정리.docx`의 표에서 학생 이름 순서대로 추출했습니다. 학생 정보와 이미지 경로는 `index.html` 안의 `studentsData` 배열에 연결되어 있습니다. 새 포스터 파일을 교체할 때는 같은 파일명을 유지하면 됩니다.

포스터 우측 하단의 `PLAY` 버튼 또는 하단 플레이어의 재생 버튼을 누르면 해당 학생의 실제 사이트가 새 탭에서 열립니다. 포스터 본문을 클릭하면 상세 화면이 열립니다.

GitHub에 올릴 때 `index.html`과 `posters/` 폴더를 저장소 루트에 함께 올리면 됩니다.
