## Steps

1. Create flow using orchestrator. (as shown in video). Download the flow file (`test.flow`).
2. Create template using UI studio. (as shown in video). Download index.ftlh file.

3. Upload `index.ftlh` to auth server at `/opt/jans/jetty/jans-auth/agama/ftl/hello` location.

    ```
     scp -r -P 22222 C:/Users/pushk/Downloads/index.ftlh root@jans-ui.jans.io:/opt/jans/jetty/jans-auth/agama/ftl/hello
    ```
4. Upload `test.flow` to auth-server at /tmp directory
   ```
    scp -r -P 22222 C:/Users/pushk/Downloads/test.flow root@jans-ui.jans.io:/tmp
   ```

5. Change directory to `/tmp` on auth-server.

6. Generate authorization token 

    ```
     curl -k -u '<jca_client_id:jca_client_secret>' -d scope='https://jans.io/oauth/config/agama.write' -d grant_type=client_credentials https://<jans-auth-server>/jans-auth/restv1/token
    ```

7. Add flow to server
   ```
     curl -k -i -H 'Authorization: Bearer <token>' -H 'Content-Type: text/plain' --data-binary @test.flow https://<jans-auth-server>/jans-config-api/api/v1/agama/test
   ```

8. Invoke authz_url with `acr_values=agama` and `customParam1=test`.

```
https://jans-ui.jans.io/jans-auth/restv1/authorize?acr_values=agama&customParam1=test&scope=openid&response_type=code&redirect_uri=https://jans-ui.jans.io/admin&client_id=d6ac93da-6043-4527-8496-b821686bb57e&state=test_state
```

9. Activate the Agama authentication script on auth-server.

![image](https://user-images.githubusercontent.com/32794267/201953362-64341fbc-e3f9-4be8-a75f-20cc2f55a444.png)

**Result**

![image](https://user-images.githubusercontent.com/32794267/201952977-757e60a1-9b29-4531-aa3b-12c3d57c4cd8.png)

