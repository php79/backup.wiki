# PHP79 Backup

## 운영 개선 사례

- 작은 파일이 수백만게 이상일 경우, rsnapshot 증분 백업의 실행이 완료되지 않던 현상 https://github.com/php79/backup/issues/3#issuecomment-251783894
 - 파일 갯수가 지나치게 많은 디렉토리는 증분 백업에서 제외하는 형태로 개선.
