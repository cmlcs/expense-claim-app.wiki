For an LWR public site, Salesforce currently requires public access and public API access for guest functionality. The expense component or wrapper needs lightningCommunity__Page to appear in Experience Builder.  [[Public Access](https://help.salesforce.com/s/articleView?id=sf.community_builder_page_access_settings.htm)]

The receipts (file upload) functionality needs:
- Allow site guest users to upload files under Salesforce Files → General Settings.
- Use the File Upload Lightning web component for LWR sites.
- Allow guest users to access public APIs for the LWR site.
- Let guest users view asset files, library files, and CMS content available to the site.

That last setting is also required when Guest User execution inserts ContentDocumentLink, not just for decorative site assets.   [Developer](https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-file-upload.html)

The Expense_Receipt_Key_fileupload__c approach is the supported Salesforce pattern for guest uploads without giving the guest access to the target record.