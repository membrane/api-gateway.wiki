###How to set Credentials for Basic Authentication in a Service Proxy ###

    <serviceProxy port="2000">
      <request>
        <groovy>
          exc.request.header.setAuthorization("user","password")
        </groovy>
      </request>
      <target host="thomas-bayer.com" port="80"/>
    </serviceProxy>