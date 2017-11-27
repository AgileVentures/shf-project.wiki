This is the proposed process for deployment to production (all steps occur on production server):

1. Deploy latest release using usual procedure

2. Run migrations

3. Bootstrap member status and 2017 payments:
```
rake users:set_member_status
rake payments:membership_2017
rake payments:branding_2017
```

Results should be see in stdout.  Also, confirm by checking logs:
```
users_member_status
membership_payment_2017
companies_branding_payment_2017
```

4. Test membership payments using dev/test HIPS account (use test SHF account or admin account)

  - In `initializers/hips_service.rb`, set these ENV vars to the values for the dev HIP account:
    - HIPS_PRIVATE_KEY
    - HIPS_PUBLIC_KEY

5. Test branding payments using dev/test HIPS account