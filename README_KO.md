# URBANCELL HAIR 무료 홈페이지 배포 안내

이 폴더는 URBANCELL HAIR의 반응형 원페이지 홈페이지 초안입니다. 블랙·차콜·그레이 기반이며, 확인되지 않은 매장 정보는 임의로 만들지 않고 자리표시자로 남겼습니다.

## 가장 추천하는 무료 공개 방법: GitHub Pages

현재 제작된 HTML 디자인을 거의 그대로 게시할 수 있는 무료 정적 호스팅 방식입니다.

### 공개 순서
1. https://github.com 에서 로그인하거나 계정을 만듭니다.
2. 우측 상단 `+` → `New repository`를 선택합니다.
3. 저장소 이름을 `urbancell-hair`로 입력합니다.
4. `Public`을 선택하고 `Create repository`를 누릅니다.
5. `Add file` → `Upload files`를 선택합니다.
6. 압축을 푼 폴더 안의 **파일들(index.html, .nojekyll, README_KO.md 및 images 폴더)**을 업로드합니다. `urbancell_hair_site` 폴더 자체를 한 단계 더 올리지 말고, 그 안의 파일이 저장소 최상위에 오도록 해주세요.
7. `Commit changes`를 누릅니다.
8. 저장소의 `Settings` → `Pages`로 이동합니다.
9. `Build and deployment`에서 `Deploy from a branch`를 선택합니다.
10. Branch는 `main`, 폴더는 `/ (root)`로 선택하고 `Save`를 누릅니다.
11. 잠시 후 Pages 화면의 `Visit site`를 누릅니다. 보통 `https://깃허브아이디.github.io/urbancell-hair/` 형식입니다. 첫 배포는 최대 10분 정도 걸릴 수 있습니다.

공식 안내: https://docs.github.com/en/pages/quickstart

### 무료 이용 조건과 주의사항
- GitHub Free에서 GitHub Pages를 쓰려면 저장소가 `Public`이어야 합니다.
- 저장소의 소스 파일도 공개되므로 비밀번호, 고객 개인정보, 내부 자료는 절대 올리지 마세요.
- 기본 `github.io` 주소는 무료입니다. `urbancellhair.com` 같은 개인 도메인은 별도 구매가 필요합니다.
- 이 홈페이지는 정적 페이지입니다. 자체 예약 접수/서버 기능은 없고, 네이버 예약 등 외부 예약 링크로 연결하는 방식입니다.
- 계정 생성, 저장소 생성, 업로드 및 공개 설정은 매장 소유자가 직접 승인·진행해야 합니다.

## 대안: Google Sites

https://sites.google.com/ 에서 새 사이트를 만들고 내용을 배치한 다음 `Publish`를 누르면 Google Sites 주소로 공개할 수 있습니다. 게시 후 `Share`에서 `Published site`를 `Public`으로 설정해야 누구나 볼 수 있습니다.

중요: Google Sites는 이 HTML 파일을 그대로 업로드해 디자인을 가져오는 방식이 아닙니다. 홈페이지의 문구와 섹션을 Google Sites 편집기에서 다시 만들어야 합니다.

공식 안내: https://support.google.com/sites/answer/6372880

## 대안: Carrd

https://carrd.co/ 에서 무료로 원페이지를 만들고 `.carrd.co` 주소로 게시할 수 있습니다. 다만 Carrd의 유료 기능에는 개인 도메인 연결, 브랜딩 제거, 폼과 임베드 등이 포함됩니다. 이 HTML 파일을 그대로 가져오는 것이 아니라 Carrd 편집기에서 다시 구성해야 합니다.

공식 안내: https://carrd.com/pro

## 실제 정보로 교체할 자리표시자
`index.html`에서 다음 문구를 검색해 실제 정보로 바꿔주세요.
- `[매장 상세 주소 입력]`
- `[영업시간 입력]`
- `[매장 전화번호 입력]`
- `[네이버 예약 또는 예약 URL 입력]`
- `[@인스타그램 계정 입력]`
- `[구글 지도 공유 링크 또는 지도 삽입 코드 연결]`

## 시술 사진 넣기
1. 실제 사진을 `images` 폴더에 넣습니다. 예: `color.jpg`, `bleach.jpg`, `perm.jpg`, `extension.jpg`, `studio.jpg`.
2. `index.html`에서 `PHOTO 01` 등의 사진 칸을 찾아 해당 칸에 배경 이미지 주소를 지정하면 됩니다. 예: `style="background-image:url('images/color.jpg')"`.
3. 고객 얼굴이 나온 사진은 게시 동의를 받은 사진만 사용하세요.

## 현재 제작 범위
- 완료: 브랜드 소개, 서비스 4종, 시술 사진 자리, 위치/지도 자리, 예약·인스타그램 자리, 모바일 반응형 레이아웃
- 남은 작업: 실제 매장 정보·링크·사진 입력, 실제 지도 연결, GitHub 계정 생성과 공개 승인
- 유료 도메인·호스팅·플랜은 구매하거나 가입하지 않았습니다.
