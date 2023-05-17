# 📋 API 設計

API 設計全般に関して、以下の記事を参考にしました。<br>
[Developers.IO 2018 で「API 設計」の話をしてきた #cmdevio2018 | DevelopersIO](https://dev.classmethod.jp/articles/cmdevio2018-api/)<br>
記事内で紹介されている API アクションという概念を取り入れ、以下のように設計しました。

| action                | method | path                                |
| --------------------- | ------ | ----------------------------------- |
| GetProfile            | GET    | /users/[userId]/profile             |
| GetProfileBaseInfo    | GET    | /users/[userId]/profile/\_baseInfo  |
| GetProfilePublished   | GET    | /users/[userId]/profile/\_published |
| PatchProfileBaseInfo  | PATCH  | /users/[userId]/profile/\_baseInfo  |
| PatchProfilePublished | PATCH  | /users/[userId]/profile/\_published |
| GetCustom             | GET    | /users/[userId]/custom              |
| PatchCustom           | PATCH  | /users/[userId]/custom              |
| ListUserLink          | GET    | /users/[userId]/links               |
| ListUserCategory      | GET    | /users/[userId]/categories          |
| ListUserVideo         | GET    | /users/[userId]/videos              |
| UpsertUserVideo       | PUT    | /users/[userId]/videos              |
| QueryProfile          | GET    | /query/profiles?slug=hoge           |
| QueryPublicResources  | GET    | /query/public-resources?slug=hoge   |

## リソース表現が異なる場合

「リソース表現が異なる」とは、同一のリソースであっても、SELECT に指定するカラムなどにより出力結果が異なることを指します。<br>
ユースケースごとにリソース表現が異なる場合にも API アクションを切り、`_`から始まるセグメントを追加してエンドポイントも分離するようにしています。<br>
表中の`GetProfileBaseInfo`と`GetProfilePublished`では、取得するカラムがそれぞれ異なります。

クエリパラメータに`fields`を渡してエンドポイントを共通化せずに、リソース表現ごとにエンドポイントを分けるようにした理由は、主に以下の 2 点。

- 共通化しているエンドポイントのコードを変更した際に、他のリクエスト元への影響を考慮しなくてもいい
- 「[API リクエストの HTTP メソッドとパスが決まれば、API アクションが決まる](https://dev.classmethod.jp/articles/cmdevio2018-api/#:~:text=API%20%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%81%AE%20HTTP%20%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%A8%E3%83%91%E3%82%B9%E3%81%8C%E6%B1%BA%E3%81%BE%E3%82%8C%E3%81%B0%E3%80%81API%20%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%8C%E6%B1%BA%E3%81%BE%E3%82%8B)」という、わかりやすさを重視した設計指針を尊重

## API アクション名の利用

HTTP メソッドとエンドポイントを一語で表せる API アクション名は、[プロジェクト内での共通用語としてはもちろん、コード内でも有効に活用できます](https://dev.classmethod.jp/articles/cmdevio2018-api/#:~:text=%E3%81%93%E3%81%93%E3%81%BE%E3%81%A7%E6%95%B4%E7%90%86%E3%81%A7%E3%81%8D%E3%82%8B%E3%81%A8%E3%80%81%E9%96%8B%E7%99%BA%E3%82%84%E9%81%8B%E7%94%A8%E3%81%AE%E7%8F%BE%E5%A0%B4%E3%81%A7%E6%99%AE%E6%AE%B5%E3%81%8B%E3%82%89%E3%80%8CAPI%20%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E5%90%8D%E3%80%8D%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E4%BC%9A%E8%A9%B1%E3%81%8C%E3%81%A7%E3%81%8D%E3%82%8B%E3%82%88%E3%81%86%E3%81%AB%E3%81%AA%E3%82%8A%E3%81%BE%E3%81%99%E3%80%82%20%E3%81%9D%E3%81%97%E3%81%A6%E3%81%93%E3%81%AE%E5%90%8D%E5%89%8D%E3%81%AF%E3%83%86%E3%82%B9%E3%83%88%E3%81%AE%E5%91%BD%E5%90%8D%E3%81%AB%E3%82%82%E6%9C%89%E5%8A%B9%E6%B4%BB%E7%94%A8%E3%81%A7%E3%81%8D%E3%81%BE%E3%81%99%E3%81%97%E3%80%81%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E4%B8%AD%E3%81%A7%E3%82%82%E7%A9%8D%E6%A5%B5%E7%9A%84%E3%81%AB%E4%BD%BF%E3%81%A3%E3%81%A6%E3%81%84%E3%81%8F%E3%81%B9%E3%81%8D%E8%A8%80%E8%91%89%E3%81%AB%E3%81%AA%E3%81%A3%E3%81%A6%E3%81%84%E3%81%8D%E3%81%BE%E3%81%99%E3%80%82)。<br>
今回は以下の用途で API アクション名を利用しています。

- データのキャッシュ管理に使用される`queryKey`
- `useQuery`, `useMutation`をラップしたカスタムフック名

> 👉 [useGetProfile.ts](https://github.com/mtkdv/FavoLink/blob/main/src/hooks/useGetProfile.ts)

```ts
export const useGetProfile = () => {
  const userId = useUserId();

  return useQuery<Profile, AxiosError>({
    queryKey: queryKeys.getProfile,
    queryFn: async () => {
      const res = await axios.get<Profile>(`/api/users/${userId}/profile`);
      return res.data;
    },
    enabled: !!userId,
    useErrorBoundary: true,
  });
};
```
