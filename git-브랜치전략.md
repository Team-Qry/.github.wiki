# git 브랜치전략 
운영에 반영되어 최종으로 merge 되는 브랜치는 main 브랜치 이다.
개발요건에 따라 개발이 완료된 후 최종 main브랜치에 merge 되는 프로세스는 다음과 같다.
 - 개발요건이 발생하여 release 브랜치를 생성
 - release 브랜치에서 개발 브랜치 생성 :: 
<img width="500" alt="메인 리파지토리" src="https://github.com/Team-Qry/.github/assets/8400461/3133f62f-28d9-4077-8e4a-5a0359766ec1">


:::tip `reactive()`속성값에 대한 interface 사용
```js
import { reactive } from 'vue';
interface Book {
  title: string;
  year?: number;
}
const book: Book = reactive({ title: 'Vue 3 Guide' });
```
:::

> [!TIP]
> Helpful advice for doing things better or more easily.
> ```python
> { % highlight python linenos % }
> code_contents
> { % endhighlight % }
> ```
