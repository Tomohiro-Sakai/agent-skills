---
name: typescript-coding-guide
description: |
  TypeScript プロジェクトのコーディングに関するプラクティスを記載する。
  TypeScript のコーディングをする際に参考にする。
  逆にコーディングしない場合は参考する必要がない。
---

## 概要
TypeScript のシンタックス、コーディング規約、ベストプラクティスをまとめたガイドラインです。
初心者から中級者へステップアップするために、「良いコード」と「悪いコード」の形式で直感的に理解できるようにしています。

## 変数と定数

### 定数は as const で宣言する

```typescript
// Bad: 型が広すぎる
const colors = ["red", "green", "blue"];
// colors の型: string[]

// Good: リテラル型として扱える
const colors = ["red", "green", "blue"] as const;
// colors の型: readonly ["red", "green", "blue"]
```

`as const` を使うことで、配列やオブジェクトをイミュータブルかつリテラル型として扱えます。

### const を優先的に使用する

```typescript
// Bad
let userName = "太郎";
var userId = 123;

// Good
const userName = "太郎";
const userId = 123;
```

再代入が必要な場合のみ `let` を使用し、`var` は使用しないでください。

## 型定義

### Interface よりも Type Alias を使う

基本的に `type` を使用し、特に必要な場合のみ `interface` を使います。

```typescript
// Good: Type Alias
type User = {
  id: number;
  name: string;
  email: string;
};

// Union 型を簡潔に表現できる
type Status = "TODO" | "IN_PROGRESS" | "COMPLETED";

// Intersection 型も簡単
type Admin = User & {
  role: "admin";
  permissions: string[];
};

// Interface が適している場合（宣言のマージが必要な場合など）
interface Window {
  customProperty: string;
}
```

`type` は Union 型や Intersection 型を扱いやすく、より柔軟です。

## Null と Undefined の扱い

### Optional Chaining と Nullish Coalescing を活用する

```typescript
// Bad
const userName = user && user.profile && user.profile.name 
  ? user.profile.name 
  : "ゲスト";

// Good
const userName = user?.profile?.name ?? "ゲスト";
```

### strict モードを有効にする

`tsconfig.json` で `strict: true` を設定し、null/undefined を明示的に扱いましょう。

```typescript
// Good: null チェックを明示的に行う
function getUserName(user: User | null): string {
  if (user === null) {
    return "ゲスト";
  }
  return user.name;
}
```

非 null アサーション演算子（`!`）は、本当に必要な場合のみ慎重に使用してください。

## 非同期処理

### async/await を使用する

```typescript
// Bad: Promise チェーン
function fetchUser(id: number): Promise<User> {
  return fetch(`/api/users/${id}`)
    .then(response => response.json())
    .catch(error => {
      console.error("ユーザー取得失敗:", error);
      throw error;
    });
}

// Good: async/await
async function fetchUser(id: number): Promise<User> {
  try {
    const response = await fetch(`/api/users/${id}`);
    return await response.json();
  } catch (error) {
    console.error("ユーザー取得失敗:", error);
    throw error;
  }
}
```

## ジェネリクス

### 再利用可能な関数には型パラメータを使う

```typescript
// Bad: any を使用
function firstElement(arr: any[]): any {
  return arr[0];
}

// Good: ジェネリクスで型安全に
function firstElement<T>(arr: T[]): T | undefined {
  return arr[0];
}

// 使用例
const numbers = [1, 2, 3];
const first = firstElement(numbers); // 型: number | undefined
```

## any 型を避ける

### unknown を使用する

```typescript
// Bad: any は型チェックを無効化する
function processData(data: any): any {
  return data.value;
}

// Good: unknown で型安全に
function processData(data: unknown): number {
  // 型ガードで安全にチェック
  if (typeof data === "object" && data !== null && "value" in data) {
    return (data as { value: number }).value;
  }
  throw new Error("不正なデータ形式");
}
```

`any` を使うと TypeScript の型チェックの恩恵を受けられなくなります。型が不明な場合は `unknown` を使い、適切な型ガードを実装しましょう。

## イミュータビリティ（不変性）

### Readonly を活用する

```typescript
// Bad: プロパティが変更可能
type Config = {
  apiUrl: string;
  timeout: number;
};

// Good: 変更不可にする
type Config = Readonly<{
  apiUrl: string;
  timeout: number;
}>;

// または
type Config = {
  readonly apiUrl: string;
  readonly timeout: number;
};

function updateConfig(config: Config): Config {
  // エラー: 読み取り専用プロパティに代入できない
  // config.timeout = 5000;
  
  // Good: 新しいオブジェクトを作成
  return { ...config, timeout: 5000 };
}
```

## クラスよりも関数と型を使う

JavaScript はプロトタイプベースの言語であり、クラスを使うと柔軟性を失います。
状態を持つクラスではなく、イミュータブルな型と純粋関数で表現しましょう。

### Bad: クラスで状態を管理

```typescript
export class Task {
  public readonly id: string;
  public readonly title: string;
  public status: "TODO" | "IN_PROGRESS" | "COMPLETED";
  public startedAt?: Date;
  public completedAt?: Date;

  constructor(id: string, title: string) {
    this.id = id;
    this.title = title;
    this.status = "TODO";
  }

  public start(): void {
    if (this.status !== "TODO") {
      console.error("タスクはすでに開始されています！");
      return;
    }
    this.status = "IN_PROGRESS";
    this.startedAt = new Date();
  }

  public complete(): void {
    if (this.status !== "IN_PROGRESS") {
      console.error("タスクはまだ開始されていません！");
      return;
    }
    this.status = "COMPLETED";
    this.completedAt = new Date();
  }
}

const task = new Task("1", "TypeScript学習");
// 問題: 完了していないのに completedAt にアクセスできてしまう
console.log(task.completedAt); // undefined だが型エラーにならない
```

クラスで状態を持つと以下の問題があります：
- 状態が不正な場合でも型エラーにならない
- メソッド内で状態を確認する必要がある
- テストが複雑になる

### Good: イミュータブルな型と純粋関数

```typescript
// タスクの基本となる共通の型を定義
type TaskBase = Readonly<{
  id: string;
  title: string;
}>;

// 「未完了」状態のタスク型
export type TodoTask = TaskBase & Readonly<{
  status: "TODO";
}>;

// 「進行中」状態のタスク型
export type InProgressTask = TodoTask & Readonly<{
  status: "IN_PROGRESS";
  startedAt: Date; // 必須プロパティ
}>;

// 「完了」状態のタスク型
export type CompletedTask = InProgressTask & Readonly<{
  status: "COMPLETED";
  completedAt: Date; // 必須プロパティ
}>;

// すべての状態を Union 型で表現
export type Task = TodoTask | InProgressTask | CompletedTask;

// 状態を変更する純粋関数
export const startTask = (todoTask: TodoTask): InProgressTask => {
  return {
    ...todoTask,
    status: "IN_PROGRESS",
    startedAt: new Date(),
  };
};

export const completeTask = (inProgressTask: InProgressTask): CompletedTask => {
  return {
    ...inProgressTask,
    status: "COMPLETED",
    completedAt: new Date(),
  };
};

// 使用例
const todoTask: TodoTask = {
  id: "1",
  title: "TypeScript学習",
  status: "TODO",
};

const inProgressTask = startTask(todoTask);
const completedTask = completeTask(inProgressTask);

// 型チェックの恩恵
// エラー: inProgressTask は completedAt を持たない
// console.log(inProgressTask.completedAt);

// OK: completedTask は completedAt を持つ
console.log(completedTask.completedAt);
```

このアプローチの利点：
- 不正な状態を型レベルで防げる
- 純粋関数なので副作用がなくテストが容易
- イミュータブルなので状態管理が明確

## Discriminated Union（判別可能な Union）

複雑な状態管理には、Discriminated Union を活用しましょう。

```typescript
type LoadingState = {
  status: "loading";
};

type SuccessState = {
  status: "success";
  data: string;
};

type ErrorState = {
  status: "error";
  error: Error;
};

type State = LoadingState | SuccessState | ErrorState;

function handleState(state: State) {
  switch (state.status) {
    case "loading":
      console.log("読み込み中...");
      break;
    case "success":
      // state.data に型安全にアクセスできる
      console.log("成功:", state.data);
      break;
    case "error":
      // state.error に型安全にアクセスできる
      console.error("エラー:", state.error.message);
      break;
  }
}
```

## ユーティリティ型を活用する

TypeScript 組み込みのユーティリティ型を積極的に使いましょう。

```typescript
type User = {
  id: number;
  name: string;
  email: string;
  age: number;
};

// 一部のプロパティをオプショナルにする
type PartialUser = Partial<User>;

// 特定のプロパティだけを選択
type UserPreview = Pick<User, "id" | "name">;

// 特定のプロパティを除外
type UserWithoutAge = Omit<User, "age">;

// すべてのプロパティを読み取り専用にする
type ReadonlyUser = Readonly<User>;

// レコード型を作成
type UserRoles = Record<string, "admin" | "user" | "guest">;
```

## 命名規則

- **型・インターフェース**: PascalCase（例: `UserProfile`, `ApiResponse`）
- **変数・関数**: camelCase（例: `userName`, `fetchData`）
- **定数**: UPPER_SNAKE_CASE（例: `MAX_RETRY_COUNT`, `API_BASE_URL`）
- **コンポーネント（React等）**: PascalCase（例: `UserProfile`, `Button`）

## 追加のガイドライン

- ESLint と Prettier でコードフォーマットを統一する
- 複雑な型には JSDoc コメントで説明を追加する
- 関数は小さく、単一責任にする
- 早期リターンでネストを減らす
