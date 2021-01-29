## LTI 1.3 Launch Overview (Platform & Tool)

This is a summary of the LTI 1.3 handshake outlined in the IMS Security Framework 1.0 Specification, [5.1 Platform-Originating Messages](https://www.imsglobal.org/spec/security/v1p0/#platform-originating-messages) aimed towards elixir developers who wish to implement LTI 1.3 into their apps.

### Step 1: Third-party Initiated Login
https://www.imsglobal.org/spec/security/v1p0/#step-1-third-party-initiated-login

An LTI launch begins with a form submission (POST) from the webpage of a platform. The **platform** crafts the form using the pre-registered tool configuration. The form can either target the current window or an iframe embedded in the page. For example, this form will target the iframe below it:

*controller.ex*
```elixir
launch_params = %{
  iss: "",
  login_hint: "",
  client_id: "",
  target_link_uri: "",
  oidc_login_url: "",
}

render(conn, "lti_launch.html", launch_params: launch_params)
```

*lti_launch.html.eex*
```html
<form action="<%= @launch_params.oidc_login_url %>" method="post" target="tool_content">
    <input type="hidden" name="iss" id="iss" value="<%= @launch_params.iss %>">
    <input type="hidden" name="login_hint" id="login_hint" value="<%= @launch_params.login_hint %>">
    <input type="hidden" name="client_id" id="client_id" value="<%= @launch_params.client_id %>">
    <input type="hidden" name="target_link_uri" id="target_link_uri" value="<%= @launch_params.target_link_uri %>">

    <button type="submit">
        Launch LTI 1.3 Tool
    </button>
</form>

<iframe src="about:blank" name="tool_content" title="Tool Content"></iframe>
```

### Step 2: Authentication Request
https://www.imsglobal.org/spec/security/v1p0/#step-2-authentication-request

When the data is POSTed, the **tool** will validate the issuer, client_id, and login_hint and issue a redirect to the platform's OIDC (OpenID Connect) endpoint to authenticate the user.

If valid, the tool will craft an OIDC GET request with the following query paramters:

```elixir
%{
  # OIDC and LTI 1.3 required params
  "scope" => "openid",
  "response_type" => "id_token",
  "response_mode" => "form_post",
  "prompt" => "none",

  # client_id that was given by POST params, also associated with the platform registration
  "client_id" => "some-client-id",

  # the tool url to redirect back to after successful login
  "redirect_uri" => "some-redirect_uri",

  # unique token associated with this request and used later to prevent CSRF
  "state" => "some-unique-token",

  # unique identifier cached by the platform to prevent replay attacks
  "nonce" => "some-unique-nonce",

  # opaque string used by the platform to validate the user session associated with the request
  "login_hint" => "some-login-hint",
}
```

The final request to the platform will look something like:  
`GET /authorize_redirect?scope=openid&response_type=id_token&... etc.`


### Step 3: Authentication Response
https://www.imsglobal.org/spec/security/v1p0/#step-3-authentication-response

The **platform** will recieve the authorize_redirect request and it will validate the OIDC params, validate the login_hint is associated with the current user session, validate the client_id is associated with a registered tool, validate the redirect_url matches one of the registered urls, and finally validate the nonce has not been used before. If valid, the platform will issue one final POST request to the tool's specified redirect_uri with the body containing the LTI 1.3 claims such as user details, context info, and any other LTI specific or custom claims that may be supported by the platform.

Because the entire LTI handshake is performed by the browser, this redirect POST can be accomplished by rendering an html form and (if enabled) using javascript to submit on the user's behalf.

```html
<!doctype html>
<html lang="en">
    <head>
        <title>You are being redirected...</title>
    </head>
    <body>
      <div>
          You are being redirected...
      </div>
        <form name="post_redirect" action="<%= @redirect_uri %>" method="post">
            <input type="hidden" name="state" value="<%= @state %>">
            <input type="hidden" name="id_token" value="<%= @id_token %>">

            <noscript>
              <input type="submit" value="Click here to continue">
            </noscript>
        </form>

        <script type="text/javascript">
          window.onload=function(){
            document.getElementsByName('post_redirect')[0].style.display = 'none';
            document.forms["post_redirect"].submit();
          }
        </script>
    </body>
</html>
```

### Step 4: Resource is displayed
https://www.imsglobal.org/spec/security/v1p0/#step-4-resource-is-displayed

Finally, if all validations have passed and the launch was successful, the LTI 1.3 resource will be displayed.