# 영어 질문 노트

## 2026-12-18 · 확률론 원서 읽기

### 1. take A as B에서 A는 어디까지일까?

> If C is a finite set, then we could take the set of all subsets as this collection.

C가 유한집합이라면 C의 모든 부분집합을 모은 집합을 이 집합족으로 삼을 수 있다.

- **If …, then …** → 만약 …라면, 그 경우에는 …이다. 여기서 then은 조건에 따른 결론을 이끈다.
- **take [A] as [B]** → A를 B로 삼다. could는 가능한 선택을 제시한다.
- **A = the set of all subsets** → 중심 명사는 set이고, of all subsets가 그 안에 무엇이 들어가는지 설명한다. 전체가 C의 멱집합을 뜻한다.
- **B = this collection** → 앞에서 말한 사건들의 집합족을 가리킨다.

**응용**　We can take zero as the reference point. → 0을 기준점으로 삼을 수 있다.

### 2. this poses mathematical technicalities에서 무엇이 문제를 일으킬까?

> … though, with assignment of probabilities in mind, this poses mathematical technicalities that are better left to a course in probability theory.

다만 확률을 부여하는 일까지 고려하면, 이렇게 할 때 수학적으로 까다로운 문제가 생긴다. 이런 문제는 확률론 강의에서 다루는 편이 낫다.

**문장의 뼈대**　[This] [poses] [mathematical technicalities].

| 표현 | 문맥에서의 의미 |
| --- | --- |
| though | 다만, 하지만 |
| with X in mind | X를 염두에 두고 |
| this | 모든 부분집합을 사건으로 삼는 선택 |
| poses | 어려움을 일으킨다. 주어 this가 단수라서 pose에 -s가 붙는다. |
| mathematical technicalities | 수학적으로 까다로운 세부 문제들 |
| that are better left to … | …에서 다루는 편이 나은. 앞의 technicalities를 꾸민다. |

**발음과 의미 구별**　pose a problem은 ‘문제를 일으키다’, possess는 ‘소유하다’라는 뜻이다. 여기서 poses를 ‘놓인다’로 읽으면 뒤에 오는 목적어를 설명할 수 없다.

**응용**　Missing data pose a problem for estimation. → 결측치는 추정에 어려움을 일으킨다.

**수학 메모**　가산 무한 표본공간에서도 멱집합 전체에 확률을 정의할 수 있다. 대표적인 어려움은 연속 구간에서 길이에 맞는 균등확률을 모든 부분집합에 부여하려 할 때 생긴다.

### 복습

1. We could take [　　　　] as [　　　　]. 첫 문장에서 두 빈칸을 채워 보자.
2. This poses a problem. / These choices pose a problem. 동사 형태가 달라지는 이유는?
3. 이 문제는 다음 장에서 다루는 편이 낫다. 영어로 어떻게 쓸까?

<details>
<summary>정답 보기</summary>

1. the set of all subsets / this collection
2. This는 3인칭 단수이고 These choices는 복수다.
3. This issue is better left to the next chapter.

</details>

### 3. be closed under ~는 연산 결과가 어디에 속한다는 뜻일까?

> … is sufficiently rich to include all possible events of interest and is closed under complements and countable unions of these events.

그 사건족은 관심 있는 모든 사건을 포함할 만큼 충분히 풍부하며, 여집합과 가산 합집합 연산에 대해 닫혀 있다.

- **sufficiently rich to include …** → …을 포함할 만큼 충분히 풍부하다.
- **is … and is …** → 두 서술어의 주어는 모두 사건족이다.
- **be closed under ~** → ~ 연산을 해도 결과가 다시 같은 모임의 원소가 된다.

표본공간이 $C$이고 사건족이 $\mathcal F$일 때,

- 여집합을 취하면 $A \in \mathcal F \Rightarrow C \setminus A \in \mathcal F$.
- 각 $A_n$이 $\mathcal F$에 속하면 $\bigcup_{n=1}^{\infty} A_n \in \mathcal F$.

**응용**　The integers are closed under subtraction. → 정수 두 개를 빼면 결과도 정수다.

**복습**　합집합이 $C$의 부분집합이라는 말만으로 충분할까? → 닫혀 있음을 보이려면 그 합집합이 $\mathcal F$의 원소임을 보여야 한다.
