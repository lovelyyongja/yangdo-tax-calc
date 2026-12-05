# 내 집 양도세 계산기

2026년 세법을 반영한 양도소득세 계산기입니다. 설치 없이 브라우저에서 바로 계산합니다.

- 공개 주소: https://lovelyyongja.github.io/yangdo-tax-calc/
- 파일: `index.html` (단일 파일, 외부 의존성 없음)

## 수정할 때

GitHub Pages는 이 저장소의 **`gh-pages` 브랜치 루트**에서 배포됩니다.
`main`의 `index.html`을 고친 뒤 아래처럼 `gh-pages`로도 올려 주세요.

```
git checkout main
# index.html 수정 후
git commit -am "수정 내용"
git push origin main

git checkout gh-pages
git checkout main -- index.html
git commit -am "배포: 수정 내용"
git push origin gh-pages
git checkout main
```

반영까지 보통 1분 안에 걸립니다.
