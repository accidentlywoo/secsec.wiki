## JSP 요소
크게 

1. Scripting Element
2. Directive Element
3. Action Tag Element

1. Scripting Element
- scriptlet : <% %>

jsp용 java파일의 _jspService()내부에 들어갈 구문

- expression : <%= %>

jsp용 java파일의 _jspService()내부에 들어갈 구문,

 out.print()를 자동호출함

- declaration : <%! %>

jsp용 java파일의 _jspService() 외부에 들어갈 구문

servlet class의 인스턴스 변수를 선언할 수 있다.

2. Directive Element
- page 지시자 : <%@ page %>

 jsp용 java 파일이 만들어질때 필요한 정보를 기술

페이지 지시자 어트리뷰트들 : contentType, import, buffer, autoFlush, isThreadSafe, session, isErrorPage, errorPage

- include 지시자 : <%@ include %>

**Action Tag Element - include tag element와 비교**

 jsp용 java파일이 만들어질때 포함

- taglib 지시자 : <%@ taglib %>



3. Action Tag Element
- standard tag element
- include tag element
- custom tag element 

## JSP 내장 변수
- request :
- response :
- out : 웹 브라우저로 HTML 코드를 출력하는 기능
javax.servlet.jsp.JspWriter ->PrintWriter.print() + BufferedWriter()
- application : 
- config : 레거시
- pageContext : 
- page : servlet은 servlet class에서 attribute를 갖을 수 없지만 jsp는 page를 지원해서, jsp 페이지별로 attribute 세팅할 수 있다.
- exception : <%@ page isErrorPage=true %> 일때만 사용가능

~Context : 기능을 모아놨다는 의미

## EL(Expression Language)
jsp에서 제공하는 element의 한계점을 보안하기 위해 새로 추가된 문법