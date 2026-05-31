# HNK Partners Website

HNK Partners 전용 정적 홈페이지입니다. 중국어 간체를 기본 언어로 하며, 한국어와 영어 전환 기능을 포함합니다.

## File structure

```text
index.html
README.md
css/style.css
js/script.js
assets/images/
```

## Image assets

아래 파일을 `assets/images/` 폴더에 넣으면 페이지에 자동 연결됩니다.

```text
hero-vault.webp
private-lounge.webp
art-storage.webp
valuables-storage.webp
secure-transport.webp
ai-concierge.webp
```

## Local preview

`index.html`을 브라우저에서 열면 바로 확인할 수 있습니다.

## Push to GitHub

GitHub에 `hnk-partners` 저장소를 만든 뒤, 이 폴더에서 아래 명령어를 실행하세요.

```bash
git init
git add .
git commit -m "Create HNK Partners website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/hnk-partners.git
git push -u origin main
```

이미 원격 저장소가 연결되어 있다면 `git remote add origin` 대신 아래처럼 확인 후 필요할 때만 변경하세요.

```bash
git remote -v
git remote set-url origin https://github.com/YOUR_USERNAME/hnk-partners.git
git push -u origin main
```
