### Kcartoon Server

* [로그인]()      /login POST
* [회원가입]()      /signup POST

* [메인페이지]()     /main GET
    * [만화보기]()     /comic/{comicIdx} GET
    * [만화투표리스트]()     /comic/{comicIdx}/vote GET
    * [만화투표하기]()      /comic/{comicIdx}/vote POST

* 랭킹
    * [랭킹]()     /ranking?sort=(user/comic) GET

* 개인정보
    * [개인정보보기]()     /user GET
    * [비밀번호수정]()     /password PUT
    * [내작품보기]()     /user/mycomic GET