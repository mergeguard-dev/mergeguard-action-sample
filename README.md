# stockroom

재고와 주문을 다루는 작은 서비스. 상품을 입고하고 주문을 받는다.

```bash
./gradlew bootRun
```

## 이 저장소는

[MergeGuard](https://github.com/mergeguard-dev/MergeGuard) GitHub Action을 다른 저장소에서 불러 쓰는 것과 포크에서 온 PR을 시험하는 공개 예제다. 코드와 데이터는 모두 시험용으로 지어낸 것이다.

- `feature/cancel-order`: 주문을 취소하면 재고를 되돌린다.
- `feature/deferred-stock`: 재고를 주문 때가 아니라 결제 확정 때 줄인다.
- 둘 다 혼자서는 문제가 없지만, 합치면 취소한 주문의 재고가 두 번 돌아와 입고 수량보다 많아진다. `mergeguard/rules.json`의 규칙이 이것을 잡는다.

This is a public sample for trying the MergeGuard GitHub Action from another repository and from fork pull requests. All code and data are synthetic.
