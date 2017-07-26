# PHP79 Backup

## v1.0.1 중요 개선 사항

- 월단위 백업인 rsnapshot monthly 가 실행되지 않는 문제 해결 https://github.com/php79/backup/issues/4

> 2016-11-05 이전에 php79 backup 을 설치하신 분은 반드시 위 링크를 참고하여, 백업 스케쥴 설정을 수정해주세요.

> '로컬 증분 백업, 원격 증분 백업'에만 해당되며, '로컬 풀 백업'은 rsnapshot 을 사용하지 않습니다.

## 운영 개선 사례

- 작은 파일이 수백만개 이상일 경우, rsnapshot 증분 백업의 실행이 완료되지 않던 현상 https://github.com/php79/backup/issues/3#issuecomment-251783894
 - 파일 갯수가 지나치게 많은 디렉토리는 증분 백업에서 제외하는 형태로 개선.

## FAQ

- [원격 증분 백업시 원격지의 디비 백업이 저장되는 위치](remote-incremental-backup-mysqldump-directory)
- [증분 백업 복구시 날짜별 디렉토리 확인](https://github.com/php79/backup/issues/5#issuecomment-317989367)