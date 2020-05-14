버저닝은 [Semantic Versioning](https://semver.org/)을 따릅니다.

## 정식 배포

- 이 버전은 삭제하지 않습니다. 

(master / v0.0.0)
```shell
# 태그
git tag -a v0.0.0 -m "Feat: Add Navigation Component"
git push origin v0.0.0

yarn build
npm publish
```

## 테스트 배포

### rc

- rc는 브랜치에서 진행한 테스트 배포 후 정식 버전을 올리기 전입니다.  
- 이 버전은 삭제하지 않지만 안정성을 보장하지 않습니다.

(master / v0.0.0-rc0)
```shell
git tag -a v0.0.0-rc0 -m "Feat: Add Navigation Component"
git push origin v0.0.0

npm publish --tag=beta
```

### test

- 브랜치에서 진행하는 테스트 배포입니다.  
- 이 버전은 확인 후 삭제될 수도 있습니다.  
- git tag는 생략합니다.

(feature branch / v0.0.0-test[n] | v0.0.0-test-[구분되는 feature naming])
```
git pull origin master --rebase

npm publish --tag=test
```