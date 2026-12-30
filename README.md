# agency-portfolio 

Welcome!!
This is the portfolio repository for Standon Agency.


---
### git의 운영관리

Virtual Drive
```
git config --global user.name "JACE"
git config --global user.email "jacekim-theal@gmail.com"
```

Virtual Drive
```
git config --local user.name "STANDON"
git config --local user.email "standon.agencyk@gmail.com"
```

Check Account
```
git config user.name 
git config user.email
```

---
### Auto-operation by virtual drive

### 참조. --global 은 드라이브와 별개
> git config --global 명령어를 실행하면 설정 파일이 프로젝트 폴더가 아닌 내 PC의 사용자 홈 폴더에 저장됩니다.
- Windows: C:\Users\사용자이름\.gitconfig
- Mac: /Users/사용자이름/.gitconfig


### 1. 드라이브별 전용 설정

- 파일 1: .gitconfig-c (C 드라이브용 계정)
```ini
[user]
  name  = 계정A_이름
  email = 계정A_이메일@example.com
```

- 파일 2: .gitconfig-d (D 드라이브용 계정)
```ini
[user]
  name = 계정B_이름
  email = 계정B_이메일@example.com
```

- 파일 3: .gitconfig-h (H 드라이브용 계정)
```ini
[user]
  name = STANDON
  email = standon.agencyk@gmail.com
```

- 파일 4: .gitconfig-i (I 드라이브용 계정)
```ini
[user]
  name = JACEKIM
  email = jacekim.theal@gmail.com
```

### 2. 기본 .gitconfig 파일 수정
> C:\Users\사용자이름\.gitconfig 파일을 열고 기존 [user] 항목은 지운 뒤, 아래 내용을 추가합니다.

```ini
[includeIf "gitdir:C:/"]
  path = .gitconfig-c

[includeIf "gitdir:D:/"]
  path = .gitconfig-d

[includeIf "gitdir:H:/"]
  path = .gitconfig-h

[includeIf "gitdir:I:/"]
  path = .gitconfig-i
```

### 3. ⚠️ 터미널의 403 Permission denied 오류 해결 방법

```error
remote: Permission to standon-lab/agency-portfolio.git denied to JaceKim-TheAL. 
fatal: unable to access ... error: 403
```

- 원인: user.name과 user.email은 커밋 기록용 이름표일 뿐입니다. 실제 git push를 할 때는 Windows 자격 증명 관리자에 저장된 기존 로그인 계정(JaceKim-TheAL)으로 GitHub에 접속을 시도하기 때문에 권한 거부(403)가 발생
- **가장 쉬운 해결책 (원격 URL에 계정 아이디 명시):**
- H: 드라이브의 터미널에서 아래 명령어를 한 번만 입력해 저장소 주소(origin)에 standon 계정의 GitHub 아이디를 붙여주세요.
```bash
git remote set-url origin https://standon-lab@github.com/standon-lab/agency-portfolio.git
git push -u origin main
```

- 이후 다시 git push를 실행하면 브라우저 로그인 창(Git Credential Manager)이 새로 뜹니다. 
- 이때 standon.agencyk@gmail.com 계정으로 로그인해 주면 이후부터는 H: 드라이브의 해당 저장소에서 오류 없이 푸시됩니다.


