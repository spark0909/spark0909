## Hi there 👋

<!--
**spark0909/spark0909** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
### 🧩 Algorithm
[solved.ac 프로필 보기](https://solved.ac/profile/star10909)

# 🛠️ 보안 실습 환경 세팅

### Burp Suite Community (웹 프록시 / 취약점 분석)
- 공식 다운로드: https://portswigger.net/burp/communitydownload
- 용도: HTTP 요청/응답 가로채기·수정, 웹 취약점 테스트

### Docker (격리된 실습 환경)
- 공식: https://www.docker.com/products/docker-desktop/
- Linux(WSL/Ubuntu) 설치:
  ```bash
  sudo apt update
  sudo apt install docker.io
  sudo systemctl start docker
  sudo usermod -aG docker $USER   # sudo 없이 쓰려면 (재로그인 필요)
  ```
- 용도: DVWA 등 취약 웹앱을 격리 컨테이너로 실행
