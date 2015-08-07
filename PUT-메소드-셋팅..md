https://spring.io/blog/2013/08/21/spring-security-3-2-0-rc1-highlights-csrf-protection/를 참고

<meta> 추가 basinlayout.ftl

`<meta name="_csrf" content="${_csrf.token}"/>`
`<!-- default header name is X-CSRF-TOKEN -->`
`<meta name="_csrf_header" content="${_csrf.headerName}"/>`

사용전에

` $(function () {`
            `var token = $("meta[name='_csrf']").attr("content");`
            `var header = $("meta[name='_csrf_header']").attr("content");`
            `$(document).ajaxSend(function(e, xhr, options) {`
                `xhr.setRequestHeader(header, token);`
            `});`
        `});`
을 onload.
put 이 잘 동작.

500 에러로 form을 binding 못할땐.

WebConfiguration 에

 @Bean
    HttpPutFormContentFilter httpPutFormContentFilter(){
        return new HttpPutFormContentFilter();
    }
를 추가.
