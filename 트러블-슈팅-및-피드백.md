# 💥 트러블 슈팅

1. 이미지 고용량 업로드 해결 문제

사진 업로드 시 2.5mb 이상인 경우, console 창을 살펴보면 에러(cors) 발생하는 것을 볼 수 있는데, 이는 장고의 settings.py에서 파일 메모리 만드는 설정이 기본으로 2.5mb로 되어있어서 고용량 파일 업로드시에 에러가 발생할 수 있다.

업로드한 이미지 파일이 2.5mb 이상일 때 발생한 에러


![스크린샷 2022-12-27 오전 10 39 12](https://user-images.githubusercontent.com/113073174/209600520-a4187cee-7971-40ac-b2ff-478deb0f454b.png)


이 경우에는 2가지 방법이 있는데,

첫번째는 settings.py 에서 직접 file._size >settings.MAX_UPLOAD_SIZE를 추가해서 제한을 풀어주는 방법이 있고,

두번째는 nginx를 사용하는 환경에서는 nginx/default.conf 파일의 http, server, location 아래에 client_max_body_size 0;을 해주는 방법이 있다.

우리팀의 경우에는 배포환경에서 저 이슈가 발생하였고, nginx를 사용하고 있기 때문에 두번째 방법으로 이미지 고용량 업로드를 해결할 수 있었다.

<img width="717" alt="스크린샷 2022-12-27 오전 10 30 40" src="https://user-images.githubusercontent.com/113073174/209600539-c580952f-833a-495a-9ef1-b160ded5703a.png">

<hr>

2. 비밀번호 초기화 이슈
    
    Django 기본 모델을 사용하여 비밀번호 초기화 기능을 구축하였는데,
    
    로컬에서는 비밀번호 초기화가 진행되었지만,
    
![password_reset](https://user-images.githubusercontent.com/113073174/209600581-392d50e8-cd84-41e0-8af5-b05a2757a507.png)

    
    
    배포 이후 진행 상황에서는 메일을 보내는 주소가 위와 같이 나타나서
    
    실제 배포되는 웹 사이트에서 기능이 작동되지 않는 것을 확인하였다.
    
    Django의 기본적인 기능을 사용할 때 도메인을 따로 설정하지 않으면
    
    해당과 같이 진행이 되는데, 이와 같은 문제를 해결하기 위해서는
    
    **Overriding**을 진행해야 했다.
    
    ```python
    # 가상환경의 python 확인
    
    /Users/사용자이름/Desktop/project/mova/venv/lib/python3.8/site-packages/django/contrib/auth
    ```
  - Django에서 기본적으로 제공하는 PasswordResetView

```python
class PasswordResetView(PasswordContextMixin, FormView):
    email_template_name = "registration/password_reset_email.html"
    extra_email_context = None
    form_class = PasswordResetForm
    from_email = None
    html_email_template_name = None
    subject_template_name = "registration/password_reset_subject.txt"
    success_url = reverse_lazy("password_reset_done")
    template_name = "registration/password_reset_form.html"
    title = _("Password reset")
    token_generator = default_token_generator

    @method_decorator(csrf_protect)
    def dispatch(self, *args, **kwargs):
        return super().dispatch(*args, **kwargs)

    def form_valid(self, form):
        opts = {
            "use_https": self.request.is_secure(),
            "token_generator": self.token_generator,
            "from_email": self.from_email,
            "email_template_name": self.email_template_name,
            "subject_template_name": self.subject_template_name,
            "request": self.request,
            "html_email_template_name": self.html_email_template_name,
            "extra_email_context": self.extra_email_context,
        }
        form.save(**opts)
        return super().form_valid(form)

INTERNAL_RESET_SESSION_TOKEN = "_password_reset_token"
```
- Overriding 진행한 [[urls.py](http://urls.py/)](http://urls.py) 설정

```python
# user/views.py

path('password_reset/', views.CustomPasswordResetView.as_view(), name='password_reset'),
# auth에 있던 view를 user/views에 넣어 views.py 내에 CustomPasswordResetView 작성
```

- Overriding을 진행한 CustomPasswordResetView

```python
class CustomPasswordResetView(PasswordResetView):
    email_template_name = "regist/password_reset_email.html"
    subject_template_name = "regist/password_reset_subject.html"
```
user/views.py에서 overriding을 진행하였다.

기본적으로 제공되는 PasswordResetView에서는 경로가

registraion/…html..로 진행이되는데 해당과 같이 진행하면

overriding한 것이 먹히지 않고 기본제공되는 view가 실행이된다.

해당과 같은 이유로 폴더명도 따로 설정을 하여

regist/password_rest_subject.html

regist/password_reset_email.html 

지정하였다.
- password_reset_subject.html (제목)

```html
{% load i18n %}{% autoescape off %}
{% blocktranslate %}MOVA의 비밀번호 재설정{% endblocktranslate %}
{% endautoescape %}
```
- password_reset_email.html (내용)

```html
{% load i18n %}{% autoescape off %}
{% blocktranslate %}MOVA의 계정 비밀번호를 초기화하기 위한 요청으로 이 이메일이 전송되었습니다.{% endblocktranslate %}

{% translate "Please go to the following page and choose a new password:" %}
{% block reset_link %}
{{ protocol }}://www.chorim.shop{% url 'password_reset_confirm' uidb64=uid token=token %}
{% endblock %}
{% translate 'Your username, in case you’ve forgotten:' %} {{ user.get_username }}

{% translate "Thanks for using our site!" %}

{% blocktranslate %}The MOVA team{% endblocktranslate %}

{% endautoescape %}
```

위와 같이 user/views.py에서 overriding을 진행하고 설정을 따로 해주니,

비밀번호 초기화에서 이메일을 보내고 나면 아래와 같이 링크를 클릭하면

비밀번호 재설정 화면이 나오는 것을 확인할 수 있었다.



   
    
    
![비밀번호재설정완료 blur](https://user-images.githubusercontent.com/113073174/209600601-2d6118ec-fddf-4ac9-9344-ef6fc4cd4d49.png)

<hr>

 3. user delete 기능 중 에러 

 1)문제 : user delete 기능 구현 중 request 한 email을 찾지 못하는 현상 발생했다. 

 2)해결 : 비교 대상이 정확하지 않다는 에러가 계속 발생. 이를 해결하기 위해 요청한 data안에 value값을 정확하게 입력해주어야 한다. 

 3)오류 코드

- user 앱의 views.py

```python
def delete(self, request):
        user = get_object_or_404(User, id=request.user.id)
        if user.email == request.data.email:
            user.delete()
            return Response("성공")
        else:
            return Response("실패")
```

4)정상 코드

```python
def delete(self, request):
        user = get_object_or_404(User, id=request.user.id)
        if user.email == request.data["email"]:
            user.delete()
            return Response("성공")
        else:
            return Response("실패")
```
<hr>

4. js를 읽지 못하는 에러 

1) 문제 : js를 작성했는데 해당 부분을 인식하지 못하는 현상이 발생했다.

2) 해결 : jquery를 맨 아래로 내려줬더니 정상적으로 작동했다. javascript는 순차적으로 위에서 부터 아래로 코드를 읽어 내려온다. 

3) 사용했던 코드

```jsx
// 회원가입, 로그인페이지 넘어가는 코드
$('.message a').click(function(){
  $('form').animate({height: "toggle", opacity: "toggle"}, "slow");
});

async function handleSigninKakao()
.
.
.
```

4) 정상 코드

```jsx
async function handleSigninKakao()
.
.
.
// 회원가입, 로그인페이지 넘어가는 코드
$('.message a').click(function(){
  $('form').animate({height: "toggle", opacity: "toggle"}, "slow");
});
```
<hr>

# ⚠️ 피드백

1. 소셜 로그인

KakaoLoginView를 통해 콜백 URL를 리턴해주고 KakaoCallbackView에  통해 카카오에서 제공하는

access 토큰을 받을 수 있었다.

access 토큰 발급 후 mova에 적용하기 위해 카카오 이메일을 통해 이미 가입된 정보가 있는지 확인을 하였으며,
확인 후 OAuth를 사용하여 JWT 토큰 방식으로 발급하여 사용할 수 있었다.

```python
class KakaoLoginView(APIView):
    def get(self, request):
        client_id = os.environ.get("SOCIAL_AUTH_KAKAO_CLIENT_ID","")
        return Response(f"[https://kauth.kakao.com/oauth/authorize?client_id={client_id}&redirect_uri={KAKAO_CALLBACK_URI}&response_type=code&scope=account_email](https://kauth.kakao.com/oauth/authorize?client_id=%7Bclient_id%7D&redirect_uri=%7BKAKAO_CALLBACK_URI%7D&response_type=code&scope=account_email)")
    
class KakaoCallbackView(APIView):
    def get(self, request):
        client_id = os.environ.get("SOCIAL_AUTH_KAKAO_CLIENT_ID", "")
        print(client_id)
        code = request.GET.get("code")

        # code로 access token 요청
        token_request = requests.get(f"https://kauth.kakao.com/oauth/token?grant_type=authorization_code&client_id={client_id}&redirect_uri={KAKAO_CALLBACK_URI}&code={code}")
        token_response_json = token_request.json()

        # 에러 발생 시 중단
        error = token_response_json.get("error", None)
        if error is not None:
            raise Response(error)
        
        access_token = token_response_json.get("access_token")
        
        profile_request = requests.post(
            "https://kapi.kakao.com/v2/user/me",
            headers={"Authorization": f"Bearer {access_token}"},
        )
        profile_json = profile_request.json()

        kakao_account = profile_json.get("kakao_account")
        email = kakao_account.get("email", None) # 이메일!
        
        try:
            # 전달받은 이메일로 등록된 유저가 있는지 탐색
            user = User.objects.get(email=email)

            # FK로 연결되어 있는 socialaccount 테이블에서 해당 이메일의 유저가 있는지 확인
            social_user = SocialAccount.objects.get(user=user)

            # 있는데 카카오계정이 아니어도 에러
            if social_user.provider != 'kakao':
                return Response({'err_msg': 'no matching social type'}, status=status.HTTP_400_BAD_REQUEST)

            # 이미 카카오로 제대로 가입된 유저 => 로그인 & 해당 유저의 jwt 발급
            data = {'access_token': access_token, 'code': code}
            accept = requests.post(f"{BASE_URL}user/kakao/login/finish/", data=data)
            accept_status = accept.status_code

            # 뭔가 중간에 문제가 생기면 에러
            if accept_status != 200:
                return Response({'err_msg': 'failed to signin'}, status=accept_status)

            accept_json = accept.json()
            accept_json.pop('user', None)
            return Response(accept_json, status=status.HTTP_200_OK)

        except User.DoesNotExist:
            # 전달받은 이메일로 기존에 가입된 유저가 아예 없으면 => 새로 회원가입 & 해당 유저의 jwt 발급
            data = {'access_token': access_token, 'code': code}
            accept = requests.post(f"{BASE_URL}user/kakao/login/finish/", data=data)
            accept_status = accept.status_code

            # 뭔가 중간에 문제가 생기면 에러
            if accept_status != 200:
                return Response({'err_msg': 'failed to signup'}, status=accept_status)

            accept_json = accept.json()
            accept_json.pop('user', None)
            return Response(accept_json)
    
class KakaoLogin(SocialLoginView):
    adapter_class = kakao_view.KakaoOAuth2Adapter
    callback_url = KAKAO_CALLBACK_URI
    client_class = OAuth2Client
```

프론트에서는 handleKakao를 통해 백엔드에서 넘겨주는
return Response를 받아와 해당 주소로 이동 하였으며,

![mova_kakao blur](https://user-images.githubusercontent.com/113073174/209601136-cf3e648e-e5c6-49e8-b0f1-a6266b8e8687.png)



카카오 로그인 완료시 위 사진과 같이 url에 code 값이 담겨오는데 해당 code값을 사용하여 백엔드 쪽에 넘겨 보내주면 KakaoCallbackView가 실행되어 reponse로 JWT토큰을 받아올 수 있었다.

```jsx
async function handleKakao(){
  const response = await fetch(`${backend_base_url}/user/kakao/login`, {
  })
  const response_json = await response.json()
  location.href = response_json
}

async function handleSigninKakao(){
  let code = new URL(window.location.href).searchParams.get("code")
  if (code != null){
    const response = await fetch(`${backend_base_url}/user/kakao/callback/?code=${code}`)
    const response_json = await response.json()
    localStorage.setItem("access", "Bearer "+response_json.access_token);
    localStorage.setItem("refresh", response_json.refresh_token);
    const base64Url = response_json.access_token.split('.')[1];
    const base64 = base64Url.replace(/-/g, '+').replace(/_/g, '/');
    const jsonPayload = decodeURIComponent(atob(base64).split('').map(function(c) {
        return '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2);
    }).join(''));
    localStorage.setItem("payload", jsonPayload);
    alert("MOVA에 오신걸 환영 합니다.")
    location.href = "main.html";
  }
}
```