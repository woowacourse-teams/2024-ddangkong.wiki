<html>
<body>
<!--StartFragment--<html>
<body>
<!--StartFragment--><h2>네이밍</h2>
<p>프론트엔드의 기본적인 코드 컨벤션은 <a href="https://github.com/airbnb/javascript">Airbnb</a>, <a href="https://github.com/airbnb/javascript">JavaScript Style Guide</a>를 따르고 있습니다.</p>
<h3>상수</h3>
<p>상수명은 <code>SNAKE_CASE</code>로 한다.</p>
<p>상수 객체의 경우, 객체 명은 <code>SNAKE_CASE</code> key값은 <code>camelCase</code> 로 한다.</p>
<pre><code class="language-jsx">// bad
const ddangKongConstants = &quot;상수&quot;

// good
const DDANGKONG_CONSTANTS = &quot;상수&quot;

const DDANGKONG = {
	name: &quot;마루&quot;
	age: 25
}
</code></pre>
<h3>컴포넌트</h3>
<p>컴포넌트, 클래스는 <code>PascalCase</code>로 한다.</p>
<pre><code class="language-jsx">// bad
const maruComponent = () =&gt; {
  // ...
}
class maru {
  // ...
}

// good
const MaruComponent = () =&gt; {
  // ...
}
class Maru {
  // ...
}
</code></pre>
<h3>컴포넌트 접미사</h3>

컴포넌트 접미사 | 의미
-- | --
container | 여러 개의 요소를 묶을 때 사용한다.
list | n개 이상의 item을 가지고 있는 ul 컴포넌트
item | List 컴포넌트 안에 있는 1개의 li 컴포넌트


<h3><strong>스타일 파일 import</strong></h3>
<pre><code class="language-tsx">import * as S from './MaruComponent.styled';
</code></pre>
<h2>함수명</h2>
<ul>
<li>함수 이름은 <code>동사</code> 로 시작해야한다.</li>
</ul>
<pre><code class="language-tsx">// bad
const validationName = () =&gt; {};

// good
const validateName = () =&gt; {};
</code></pre>
<ul>
<li>라우터 (페이지 이동) 함수 한정으로 to, with, from 과 같은 단어를 사용해서 네이밍한다.</li>
</ul>
<pre><code class="language-tsx">// bad
const routeHome = () =&gt; {};

// good
const goToHome = () =&gt; {};
</code></pre>
<ul>
<li>event Handler에서 props는 <code>handle-*</code>, 메소드 자체도 <code>on-*</code> 으로 통일하여 네이밍한다.</li>
</ul>
<pre><code class="language-tsx">// bad
&lt;Component onClick={onClick} /&gt;

// good
&lt;Component onClick={handleClick} /&gt;
</code></pre>
<ul>
<li>event 객체에서 가져올 수 있는 값으로 함수를 실행시키는 경우, 인라인 함수를 사용하지 않는다.</li>
</ul>
<pre><code class="language-tsx">// bad
&lt;Component onClick={(e) =&gt; {}} /&gt;

// good
&lt;Component onClick={handleClickMap} /&gt;
</code></pre>
<h2>타입 선언 (type vs interface)</h2>
<ul>
<li>type : 단일 또는 유니온 타입</li>
<li>interface : 객체 타입</li>
<li>Props의 타입 or interface는 <code>컴포넌트명</code> + <code>Props</code>로 해당 컴포넌트 최상단에 정의한다.</li>
</ul>
<pre><code class="language-tsx">// BAD
interface Props {...}

// GOOD
interface MayBeFineProps {...}
</code></pre>
<ul>
<li>hook인 경우 ⇒ <code>use-*-Props</code> , 커스텀 훅의 파라미터 타입을 지정할 때 <code>props 접미사</code> 를 붙인다.</li>
</ul>
<pre><code class="language-tsx">interface UseLocalStorageProps {}

const useLocalStorage = () =&gt; {}
</code></pre>
<ul>
<li>제너릭은 T, V 와 같이 하나의 글자로만 사용한다.</li>
</ul>
<pre><code class="language-tsx">const exam = &lt;T&gt;() =&gt; { return data: T }
</code></pre>
<h2>컴포넌트</h2>
<h3>선언방식</h3>
<p>화살표 함수를 이용한 표현식으로 작성</p>
<pre><code class="language-tsx">const SundayComponent = () =&gt; {}
</code></pre>
<h3><strong>컴포넌트 Props (객체 vs 모든 속성 넘겨주기)</strong></h3>
<p>props가 3개 이하인 경우 모든 속성을 넘겨주고, 그 이상일 경우 객체로 넘겨준다.</p>
<pre><code class="language-tsx">&lt;Component id={product.id} name={product.name} src={product.imageSrc} /&gt;

&lt;Component product={product} /&gt;
</code></pre>
<h3>default export / named export</h3>
<p>한 파일에서 1개만 내보내는 경우 default export, 그 이상 내보내는 경우 named export를 사용한다.</p>
<p>컴포넌트 : default export</p>
<p>함수 : named export</p>
<p>훅 : default export</p>
<h3>css 선언 순서 맞추기</h3>
<ul>
<li><a href="https://velog.io/@kingmo/CSS-%EC%84%A0%EC%96%B8%EC%88%9C%EC%84%9C-%EB%B0%8F-%EA%B7%9C%EC%B9%99"><a href="https://velog.io/@kingmo/CSS-%EC%84%A0%EC%96%B8%EC%88%9C%EC%84%9C-%EB%B0%8F-%EA%B7%9C%EC%B9%99">https://velog.io/@kingmo/CSS-선언순서-및-규칙</a></a></li>
</ul>
<h3>css 크기 단위</h3>
<p>모든 속성의 크기는 <code>rem</code> 단위로 작성한다.</p>
<h3>디렉토리 구조</h3>
<p>common은 컴포넌트 자체로 존재할 수 있는 공통 컴포넌트, layout은 페이지 레이아웃을 구성하는 구조적인 공통 컴포넌트를 담는 디렉토리다.</p>
<pre><code class="language-tsx">📦src
┣ 📂assets
┃ ┣ 📂 images
┣ 📂apis
┣ 📂components
┃ ┣ 📂common
┃ ┃ ┣ 📂Button
┃ ┃ ┃ ┣ 📜Button.tsx
┃ ┃ ┃ ┣ 📜Button.styled.ts
┃ ┃ ┃ ┗ 📜Button.stories.tsx
┃ ┣ 📂layout
┃ ┃ ┣ 📂Header
┃ ┣ 📂product
┃ ┃ ┣ 📂ProductItem
┣ 📂constants
┣ 📂mocks
┃ ┣ 📂handlers
┃ ┣ 📂data
┃ ┣ 📜browser.ts
┣ 📂hooks
┃ ┣ 📂common
┃ ┃ ┣ 📜useModal.ts
┃ ┣ 📜useProduct.ts
┣ 📂pages
┃ ┣ 📜ProductListPage.ts
┣ 📂styles
┣ 📂types
┣ 📂utils
┣ 📂router
┃ ┣ 📜index.tsx
┣ 📜App.tsx
┣ 📜index.tsx
</code></pre>
<!-- notionvc: 8e230792-883f-4cd6-8f77-7ef4a2d4b358 --><!--EndFragment-->
</body>
</html>적인 코드 컨벤션은 <a href="https://github.com/airbnb/javascript">Airbnb</a>, <a href="https://github.com/airbnb/javascript">JavaScript Style Guide</a>를 따르고 있습니다.</p>
<h3>상수</h3>
<p>상수명은 <code>SNAKE_CASE</code>로 한다.</p>
<p>상수 객체의 경우, 객체 명은 <code>SNAKE_CASE</code> key값은 <code>camelCase</code> 로 한다.</p>
<pre><code class="language-jsx">// bad
const ddangKongConstants = &quot;상수&quot;

// good
const DDANGKONG_CONSTANTS = &quot;상수&quot;

const DDANGKONG = {
	name: &quot;마루&quot;
	age: 25
}
</code></pre>
<h3>컴포넌트</h3>
<p>컴포넌트, 클래스는 <code>PascalCase</code>로 한다.</p>
<pre><code class="language-jsx">// bad
const maruComponent = () =&gt; {
  // ...
}
class maru {
  // ...
}

// good
const MaruComponent = () =&gt; {
  // ...
}
class Maru {
  // ...
}
</code></pre>
<h3>컴포넌트 접미사</h3>

컴포넌트 접미사 | 의미
-- | --
container | 여러 개의 요소를 묶을 때 사용한다.
list | n개 이상의 item을 가지고 있는 ul 컴포넌트
item | List 컴포넌트 안에 있는 1개의 li 컴포넌트


<h3><strong>스타일 파일 import</strong></h3>
<pre><code class="language-tsx">import * as S from './MaruComponent.styled';
</code></pre>
<h2>함수명</h2>
<ul>
<li>함수 이름은 <code>동사</code> 로 시작해야한다.</li>
</ul>
<pre><code class="language-tsx">// bad
const validationName = () =&gt; {};

// good
const validateName = () =&gt; {};
</code></pre>
<ul>
<li>라우터 (페이지 이동) 함수 한정으로 to, with, from 과 같은 단어를 사용해서 네이밍한다.</li>
</ul>
<pre><code class="language-tsx">// bad
const routeHome = () =&gt; {};

// good
const goToHome = () =&gt; {};
</code></pre>
<ul>
<li>event Handler에서 props는 <code>handle-*</code>, 메소드 자체도 <code>on-*</code> 으로 통일하여 네이밍한다.</li>
</ul>
<pre><code class="language-tsx">// bad
&lt;Component onClick={onClick} /&gt;

// good
&lt;Component onClick={handleClick} /&gt;
</code></pre>
<ul>
<li>event 객체에서 가져올 수 있는 값으로 함수를 실행시키는 경우, 인라인 함수를 사용하지 않는다.</li>
</ul>
<pre><code class="language-tsx">// bad
&lt;Component onClick={(e) =&gt; {}} /&gt;

// good
&lt;Component onClick={handleClickMap} /&gt;
</code></pre>
<h2>타입 선언 (type vs interface)</h2>
<ul>
<li>type : 단일 또는 유니온 타입</li>
<li>interface : 객체 타입</li>
<li>Props의 타입 or interface는 <code>컴포넌트명</code> + <code>Props</code>로 해당 컴포넌트 최상단에 정의한다.</li>
</ul>
<pre><code class="language-tsx">// BAD
interface Props {...}

// GOOD
interface MayBeFineProps {...}
</code></pre>
<ul>
<li>hook인 경우 ⇒ <code>use-*-Props</code> , 커스텀 훅의 파라미터 타입을 지정할 때 <code>props 접미사</code> 를 붙인다.</li>
</ul>
<pre><code class="language-tsx">interface UseLocalStorageProps {}

const useLocalStorage = () =&gt; {}
</code></pre>
<ul>
<li>제너릭은 T, V 와 같이 하나의 글자로만 사용한다.</li>
</ul>
<pre><code class="language-tsx">const exam = &lt;T&gt;() =&gt; { return data: T }
</code></pre>
<h2>컴포넌트</h2>
<h3>선언방식</h3>
<p>화살표 함수를 이용한 표현식으로 작성</p>
<pre><code class="language-tsx">const SundayComponent = () =&gt; {}
</code></pre>
<h3><strong>컴포넌트 Props (객체 vs 모든 속성 넘겨주기)</strong></h3>
<p>props가 3개 이하인 경우 모든 속성을 넘겨주고, 그 이상일 경우 객체로 넘겨준다.</p>
<pre><code class="language-tsx">&lt;Component id={product.id} name={product.name} src={product.imageSrc} /&gt;

&lt;Component product={product} /&gt;
</code></pre>
<h3>default export / named export</h3>
<p>한 파일에서 1개만 내보내는 경우 default export, 그 이상 내보내는 경우 named export를 사용한다.</p>
<p>컴포넌트 : default export</p>
<p>함수 : named export</p>
<p>훅 : default export</p>
<h3>css 선언 순서 맞추기</h3>
<ul>
<li><a href="https://velog.io/@kingmo/CSS-%EC%84%A0%EC%96%B8%EC%88%9C%EC%84%9C-%EB%B0%8F-%EA%B7%9C%EC%B9%99"><a href="https://velog.io/@kingmo/CSS-%EC%84%A0%EC%96%B8%EC%88%9C%EC%84%9C-%EB%B0%8F-%EA%B7%9C%EC%B9%99">https://velog.io/@kingmo/CSS-선언순서-및-규칙</a></a></li>
</ul>
<h3>css 크기 단위</h3>
<p>모든 속성의 크기는 <code>rem</code> 단위로 작성한다.</p>
<h3>디렉토리 구조</h3>
<p>common은 컴포넌트 자체로 존재할 수 있는 공통 컴포넌트, layout은 페이지 레이아웃을 구성하는 구조적인 공통 컴포넌트를 담는 디렉토리다.</p>
<pre><code class="language-tsx">📦src
┣ 📂assets
┃ ┣ 📂 images
┣ 📂apis
┣ 📂components
┃ ┣ 📂common
┃ ┃ ┣ 📂Button
┃ ┃ ┃ ┣ 📜Button.tsx
┃ ┃ ┃ ┣ 📜Button.styled.ts
┃ ┃ ┃ ┗ 📜Button.stories.tsx
┃ ┣ 📂layout
┃ ┃ ┣ 📂Header
┃ ┣ 📂product
┃ ┃ ┣ 📂ProductItem
┣ 📂constants
┣ 📂mocks
┃ ┣ 📂handlers
┃ ┣ 📂data
┃ ┣ 📜browser.ts
┣ 📂hooks
┃ ┣ 📂common
┃ ┃ ┣ 📜useModal.ts
┃ ┣ 📜useProduct.ts
┣ 📂pages
┃ ┣ 📜ProductListPage.ts
┣ 📂styles
┣ 📂types
┣ 📂utils
┣ 📂router
┃ ┣ 📜index.tsx
┣ 📜App.tsx
┣ 📜index.tsx
</code></pre>
<!-- notionvc: 8e230792-883f-4cd6-8f77-7ef4a2d4b358 --><!--EndFragment-->
</body>
</html>## 네이밍

프론트엔드의 기본적인 코드 컨벤션은 [[Airbnb](https://github.com/airbnb/javascript)](https://github.com/airbnb/javascript), [[JavaScript Style Guide](https://github.com/airbnb/javascript)](https://github.com/airbnb/javascript)를 따르고 있습니다.

### 상수

상수명은 `SNAKE_CASE`로 한다.

상수 객체의 경우, 객체 명은 `SNAKE_CASE` key값은 `camelCase` 로 한다.

```jsx
// bad
const ddangKongConstants = "상수"

// good
const DDANGKONG_CONSTANTS = "상수"

const DDANGKONG = {
	name: "마루"
	age: 25
}
```

### 컴포넌트

컴포넌트, 클래스는 `PascalCase`로 한다.

```jsx
// bad
const maruComponent = () => {
  // ...
}
class maru {
  // ...
}

// good
const MaruComponent = () => {
  // ...
}
class Maru {
  // ...
}
```

### 컴포넌트 접미사

| 컴포넌트 접미사 | 의미 |
| --- | --- |
| container | 여러 개의 요소를 묶을 때 사용한다. |
| list | n개 이상의 item을 가지고 있는 ul 컴포넌트 |
| item | List 컴포넌트 안에 있는 1개의 li 컴포넌트 |

### 스타일 컴포넌트 접미사

| 스타일 컴포넌트 접미사 | 의미 |
| --- | --- |
| Layout | 최상위 레이아웃을 설정할 때 사용한다. |
| Container | 여러 개의 요소를 묶을 때 사용한다. |
| Wrapper | 하나의 요소를 묶을 때 사용한다. |
| List | ul태그를 사용할 때 권장한다. |
| Item | li태그, 반복되는 요소를 사용할 때 권장한다. |

### **스타일 파일 import**

```tsx
import * as S from './MaruComponent.styled';
```

## 함수명

- 함수 이름은 `동사` 로 시작해야한다.

```tsx
// bad
const validationName = () => {};

// good
const validateName = () => {};
```

- 라우터 (페이지 이동) 함수 한정으로 to, with, from 과 같은 단어를 사용해서 네이밍한다.

```tsx
// bad
const routeHome = () => {};

// good
const goToHome = () => {};
```

- event Handler에서 props는 `handle-*`, 메소드 자체도 `on-*` 으로 통일하여 네이밍한다.

```tsx
// bad
<Component onClick={onClick} />

// good
<Component onClick={handleClick} />
```

- event 객체에서 가져올 수 있는 값으로 함수를 실행시키는 경우, 인라인 함수를 사용하지 않는다.

```tsx
// bad
<Component onClick={(e) => {}} />

// good
<Component onClick={handleClickMap} />
```

## 타입 선언 (type vs interface)

- type : 단일 또는 유니온 타입
- interface : 객체 타입
- Props의 타입 or interface는 `컴포넌트명` + `Props`로 해당 컴포넌트 최상단에 정의한다.

```tsx
// BAD
interface Props {...}

// GOOD
interface MayBeFineProps {...}
```

- hook인 경우 ⇒ `use-*-Props` , 커스텀 훅의 파라미터 타입을 지정할 때 `props 접미사` 를 붙인다.

```tsx
interface UseLocalStorageProps {}

const useLocalStorage = () => {}
```

- 제너릭은 T, V 와 같이 하나의 글자로만 사용한다.

```tsx
const exam = <T>() => { return data: T }
```

## 컴포넌트

### 선언방식

화살표 함수를 이용한 표현식으로 작성

```tsx
const SundayComponent = () => {}
```

### **컴포넌트 Props (객체 vs 모든 속성 넘겨주기)**

props가 3개 이하인 경우 모든 속성을 넘겨주고, 그 이상일 경우 객체로 넘겨준다.

```tsx
<Component id={product.id} name={product.name} src={product.imageSrc} />

<Component product={product} />
```

### default export / named export

한 파일에서 1개만 내보내는 경우 default export, 그 이상 내보내는 경우 named export를 사용한다.

컴포넌트 : default export

함수 : named export

훅 : default export

### css 선언 순서 맞추기

- [[https://velog.io/@kingmo/CSS-선언순서-및-규칙](https://velog.io/@kingmo/CSS-%EC%84%A0%EC%96%B8%EC%88%9C%EC%84%9C-%EB%B0%8F-%EA%B7%9C%EC%B9%99)](https://velog.io/@kingmo/CSS-%EC%84%A0%EC%96%B8%EC%88%9C%EC%84%9C-%EB%B0%8F-%EA%B7%9C%EC%B9%99)

### css 크기 단위

모든 속성의 크기는 `rem` 단위로 작성한다.

### 디렉토리 구조

common은 컴포넌트 자체로 존재할 수 있는 공통 컴포넌트, layout은 페이지 레이아웃을 구성하는 구조적인 공통 컴포넌트를 담는 디렉토리다.

```tsx
📦src
┣ 📂assets
┃ ┣ 📂 images
┣ 📂apis
┣ 📂components
┃ ┣ 📂common
┃ ┃ ┣ 📂Button
┃ ┃ ┃ ┣ 📜Button.tsx
┃ ┃ ┃ ┣ 📜Button.styled.ts
┃ ┃ ┃ ┗ 📜Button.stories.tsx
┃ ┣ 📂layout
┃ ┃ ┣ 📂Header
┃ ┣ 📂product
┃ ┃ ┣ 📂ProductItem
┣ 📂constants
┣ 📂mocks
┃ ┣ 📂handlers
┃ ┣ 📂data
┃ ┣ 📜browser.ts
┣ 📂hooks
┃ ┣ 📂common
┃ ┃ ┣ 📜useModal.ts
┃ ┣ 📜useProduct.ts
┣ 📂pages
┃ ┣ 📜ProductListPage.ts
┣ 📂styles
┣ 📂types
┣ 📂utils
┣ 📂router
┃ ┣ 📜index.tsx
┣ 📜App.tsx
┣ 📜index.tsx
```