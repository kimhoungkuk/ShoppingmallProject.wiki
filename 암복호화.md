# jasypt 는 IV 에 있습니다 
(아직 전체 수정중)

## I. 암호
 - **암호(Cryptography)** : 해독 불가능한 형태로 변환하거나 암호화된 메시지를 해독 가능한 형태로 변환하는 기술

## II. 암호(비밀번호)의 종류
   ### 1) 평문(Plaintext) : 해독 가능한 형태의 텍스트 ("123456") <br>
   - 단순 텍스트("123456")로 패스워드를 저장하는 것은 범죄를 저지르는 것이나 다름없다. <br>아직도 이런 방법을 사용하고 있다면 지금 당장 변경해야 한다.

   ### 2) 암호문(Ciphertext) : 해독 불가능한 형태의 텍스트 ("21fefa$fae!") <br>
   - 단순 텍스트("123456")로 된 패스워드를 암호화하여 나타낸 텍스트("21fefa$fae!") <br>
     ("123456") == ("21fefa$fae!")

## III. 암호화(Encryption)&복호화(Decryption)
  - 암호화(Encryption) : 평문("123456")을 암호문("21fefa$fae!")으로 **변환하는 과정**<br>
  - 복호화(Decryption) : 암호문("21fefa$fae!")을 평문("123456")으로 **변환하는 과정**
    

    **이제 어떻게 변환되는지 알아보자!**
    ### 1) 변환 알고리즘 <br>
       - 암호화 변환 과정에는 2 가지 알고리즘을 사용한다. <br>
          - 단방향 알고리즘 : 복호화가 필요없는 암호 <br>
          - 양방향 알고리즘 : 암호화 + 복호화 모두 사용하는 암호
         ### 1-1). 단방향 알고리즘 
           - 평문을 암호화 했을 때 다시 평문으로 되돌릴 수 없는 암호화 (복호화 할 수 없다) <br>
         ex) 사용자 패스워드 (사용자패스워드는 다시 복호화해서 식별할 필요가없다) <br>

             ### a)단방향 암호의 종류 (해시함수 대표적인것만 모음) <br>
                해시 함수사용의 중요성 (http://ppss.kr/archives/16823 STEP2, 3부분참고)<br>
               - SHA(대표적인 해시함수)<br>

               - (아래는 sha를 보안해 좀더 쉽게사용가능)           
               - bcrypt  <br>
               - scrypt <br>
               - PBKDF2 <br>

                해시함수 보안(솔팅-다이제스트) http://d2.naver.com/helloworld/318732 <br>
http://ppss.kr/archives/16823 STEP4참고 <br>

             ### b)실제 적용 코드
                - SHA (http://blog.kindler.io/java-encrypt/) <br>
                - bcrypt (http://vip00112.tistory.com/39, http://kingle1024.tistory.com/11) <br>
                - scrypt (url 안나옴) PBKDF2의 강화판. 굼벵이 같은 해싱 속도로 유명하다<br>
                - PBKDF2 (url 안나옴) 미국 정부기관에서 승인할 정도로 검증된 암호학적 해시 알고리즘이다.<br>
                - Bcrypt를 제일 많이쓴다고 한다 <br>

         ### 1-2) 양방향 알고리즘 
           - 평문을 암호화 하며, 다시 평문으로 되돌릴 수 있다(암호화+복호화) <br>
               ex) 이름,주소,연락처 (재 사용성이 많은 내용은 복호화가 필요하다) 
             ### a) 양방향 암호의 종류 
                **a-1) 대칭형(비밀키 암호) :** 암호화 할때 사용한 key == 복호화 할때 사용하는 key <br>
                       주로 데이터 통신 암호화에 많이 쓰인다
                - AES (현재 가장 보편적으로 쓰이는 암호화 방식은 현 미국 표준 방식인 AES. 128~256비트 키를 적용할수 있어 보안성이 뛰어나며 공개된 알고리즘이라 누구나 사용할 수 있다.)

                **a-2) 비대칭형(공개키 암호) :** 암호화 할때 사용한 key != 복호화 할때 사용하는 key <br>
                      주로 인증에 많이 쓰인다
                - RSA (공개키 암호시스템의 하나로 암호화뿐만 아니라 전자서명이 가능한 최초의 알고리즘) <br>

                  대칭/비대칭형 비교: https://sungjk.github.io/2016/09/30/Security.html

             ### b)실제 적용 코드
                - AES (http://blog.kindler.io/java-encrypt/) <br>
                - RSA (https://www.holaxprogramming.com/2017/06/12/encryption-with-rsa/) <br>

암호종류 위키: https://namu.wiki/w/%EC%95%94%ED%98%B8%20%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98 <br>
암호화 개념참고 :http://blog.kindler.io/java-encrypt/ <br>
참고자료: http://www.codeok.net/%ED%8C%A8%EC%8A%A4%EC%9B%8C%EB%93%9C%20%EB%B3%B4%EC%95%88%EC%9D%98%20%EA%B8%B0%EC%88%A0
# IV. Jasypt (제이 싀뜨)
  - 전부다 필요없다 Jasypt로 단방향 양방향 모두 구현이 가능하다

 db properties 적용방법  
http://blusky10.tistory.com/266