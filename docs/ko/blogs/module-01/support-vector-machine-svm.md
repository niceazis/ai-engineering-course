# How does a Support Vector Machine (SVM) work? — 한국어 독립 학습 노트

> 원문: https://outcomeschool.com/blog/support-vector-machine-svm
> **검증 한계:** 원문 웹페이지를 직접 열람할 수 없었습니다. 공식 upstream README의 레슨 제목·설명·공개 학습 목차만 직접 확인했습니다. 원문의 그림·본문 전체·세부 수치와 예제는 검증되지 않았습니다. 아래 해설과 계산은 이 문서에서 별도로 작성했습니다.

## 1. 개념과 동작

분류 경계와 가장 가까운 표본 사이 마진을 크게 만드는 모델입니다. C가 크면 오분류를 덜 허용하고 커널 RBF의 gamma가 크면 경계가 지나치게 복잡해질 수 있습니다.

## 2. 단계별 이해

1. **문제 정의:** 데이터, 정답 및 목적 지표를 정합니다. 이 방법이 필요한 조건과 단순한 대안을 함께 정리합니다.
2. **계산 또는 실행:** 앞에서 설명한 규칙을 한 사례에 적용하고 중간 값·판단 근거를 기록합니다.
3. **결과 해석:** 수치가 어떤 결정을 뒷받침하는지 설명하고, 단순 지표 하나로 성능 전체를 판단하지 않습니다.
4. **변화와 예외:** 표본 분포·학습 조건·임계값이 바뀌는 상황에서 결과가 얼마나 안정적인지 검증합니다.

## 3. Upstream README가 공개한 학습 범위

- What is a Support Vector Machine?
- What does it mean to separate data?
- Drawing a line: the decision boundary
- Many lines are possible, which one is best?
- The margin and why we want it large
- Support Vectors: the most important points
- A numeric example
- What if the data overlaps? (Soft Margin)
- What if the data cannot be separated by a straight line? (The Kernel Trick)
- Common kernels
- Seeing it in code
- Advantages and disadvantages
- Where SVM is used

공개 소개: In this blog, we will learn about Support Vector Machines (SVM). We will also see how an SVM draws a decision boundary, why we want a large margin, what support vectors are, how the soft margin handles overlapping data, how the kernel trick handles data that cannot be separated by a straight line, and where SVM works well and where it fails.

위 영문 목록과 소개는 **확인 가능한 저장소의 원문 표현**입니다. 이 문서에서 작성한 한국어 해설과 구분하기 위해 그대로 표기했습니다.

## 4. 실무 검증과 실패 시나리오

핵심 입력을 재현 가능한 형태로 저장하고, 학습에 사용하지 않은 데이터에서 비교합니다. 실제 서비스에서는 평균 수치 외에 오류의 종류·빈도·비용을 측정합니다. 데이터 누수, 클래스 불균형, 학습과 추론의 전처리 차이, 분포 변화가 있을 때 효과가 유지되는지 확인해야 합니다. 위 개념의 모든 변형에 이 점검표가 동일하게 충분한 것은 아니므로 과제에 맞는 추가 검증이 필요합니다.

## 5. 학습 확인 질문

1. How does a Support Vector Machine (SVM) work?의 입력, 출력, 계산 단계는 각각 무엇인가요?
2. 어떤 조건에서 더 단순한 방법보다 유리한가요?
3. 어떤 데이터 또는 설정 변경에서 실패할 수 있나요?
4. 직접 계산한 예제의 값을 바꿔 결과를 다시 설명할 수 있나요?

## 출처와 범위

- [공식 Upstream README](https://github.com/amitshekhariitbhu/ai-engineering-course) — 레슨 제목, 순서, 공개 목차의 출처.
- [Outcome School 원문](https://outcomeschool.com/blog/support-vector-machine-svm) — **원문 본문 직접 열람 실패, 미검증**.
- [모듈 1 요약](../../module-01.md) — 학습 순서와 관련 노트.
