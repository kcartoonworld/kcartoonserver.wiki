### Kcartoon Server

```
baseURL : 13.125.48.35:5309
```

* 유저 관리
   * [로그인](https://github.com/kcartoonworld/kcartoonserver/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8)      /login POST
   * [회원가입](https://github.com/kcartoonworld/kcartoonserver/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)      /signup POST
------
* [메인페이지](https://github.com/kcartoonworld/kcartoonserver/wiki/%EB%A9%94%EC%9D%B8%ED%8E%98%EC%9D%B4%EC%A7%80)     /comic GET
    * [만화보기](https://github.com/kcartoonworld/kcartoonserver/wiki/%EB%A7%8C%ED%99%94%EB%B3%B4%EA%B8%B0)     /comic/{comicIdx} GET
    * [만화 업로드](https://github.com/kcartoonworld/kcartoonserver/wiki/%EB%A7%8C%ED%99%94-%EC%97%85%EB%A1%9C%EB%93%9C)   /comic/upload POST
    * [만화투표리스트](https://github.com/kcartoonworld/kcartoonserver/wiki/%EB%A7%8C%ED%99%94%ED%88%AC%ED%91%9C%EB%A6%AC%EC%8A%A4%ED%8A%B8)     /comic/{comicIdx}/vote GET
    * [만화투표하기](https://github.com/kcartoonworld/kcartoonserver/wiki/%EB%A7%8C%ED%99%94%ED%88%AC%ED%91%9C%ED%95%98%EA%B8%B0)      /comic/{comicIdx}/vote POST
    * [만화 컷 업로드](https://github.com/kcartoonworld/kcartoonserver/wiki/%EB%A7%8C%ED%99%94-%EC%BB%B7-%EC%97%85%EB%A1%9C%EB%93%9C) /comic/{comicIdx}/upload POST
------
* 랭킹
    * [랭킹](https://github.com/kcartoonworld/kcartoonserver/wiki/%EB%9E%AD%ED%82%B9)     /ranking?sort=(user/comic) GET
------
* 개인정보
    * [개인정보보기](https://github.com/kcartoonworld/kcartoonserver/wiki/%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4%EB%B3%B4%EA%B8%B0)     /user GET
    * [비밀번호수정](https://github.com/kcartoonworld/kcartoonserver/wiki/%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8%EC%88%98%EC%A0%95)     /user/password PUT
    * [내작품보기](https://github.com/kcartoonworld/kcartoonserver/wiki/%EB%82%B4%EC%9E%91%ED%92%88%EB%B3%B4%EA%B8%B0)     /user/mycomic GET