https://www.google.com/recaptcha/admin#list - на сайте указываем домен и получаем там ключ и секретный ключ

Подключаем капчу
<script src='https://www.google.com/recaptcha/api.js'></script>
<div class="g-recaptcha" data-sitekey="ключ"></div>

в контроллере подключаем библиотеку
**use RecaptchaGoogle\reCaptcha as capt;**
в конструкторе или методе создаем объект
**$this->_captcha = new capt();**

далее код
`$res = $this->_captcha->checkCaptcha("секретный ключ",$this->_req->reqPost("g-recaptcha-response"));`
`if($res->success){`
    `//пользователь прошел проверку`
`}else{`
    `//не прошел капчу`
`}`