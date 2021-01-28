## LTI 1.3 Launch (Tool)


## LTI 1.3 Launch (Platform)

An LTI launch begins with a form submission (POST) from the webpage of a platform. The platform crafts the form using the pre-registered tool configuration. The form can either target the current window or an iframe embedded in the page. For example, this form will target the iframe below it:
```
controller.ex
-----------------------------------------------
    launch_params = %{
      iss: "",
      login_hint: "",
      client_id: "",
      target_link_uri: "",
      oidc_login_url: "",
    }

    render(conn, "lti_launch.html", launch_params: launch_params)

lti_launch.html.eex
-----------------------------------------------
    <form action="<%= @launch_params.oidc_login_url %>" class="hide" method="POST" target="tool_content">
      <input type="hidden" name="iss" id="iss" value="<%= @launch_params.iss %>">
      <input type="hidden" name="login_hint" id="login_hint" value="<%= @launch_params.login_hint %>">
      <input type="hidden" name="client_id" id="client_id" value="<%= @launch_params.client_id %>">
      <input type="hidden" name="target_link_uri" id="target_link_uri" value="<%= @launch_params.target_link_uri %>">

      <button class="btn btn-primary" type="submit">
        Launch LTI 1.3 Tool
      </button>
    </form>

    <iframe src="about:blank" name="tool_content" title="Tool Content"></iframe>
```

When the data is POSTed, the tool will validate the issuer, client_id, and login_hint and issue a redirect to the platform's OIDC (OpenID Connect) endpoint to authenticate the user