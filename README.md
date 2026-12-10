# Aleph Alpha integration in Nextcloud

This app implements a free prompt provider which can be used together with the [Gpt Free Prompt app](https://apps.nextcloud.com/apps/gptfreeprompt).

## Ethical AI Rating
### Rating for Text generation using Aleph Alpha API: 🔴

Negative:
* the software for training and inference of this model is proprietary, limiting running it locally or training by yourself
* the trained model is not freely available, so the model can not be run on-premises
* the training data is not freely available, limiting the ability of external parties to check and correct for bias or optimise the model's performance and CO2 usage.

Learn more about the Nextcloud Ethical AI Rating [in our blog](https://nextcloud.com/blog/nextcloud-ethical-ai-rating/).

## 🔧 Configuration

### Admin settings

There is a "Connected accounts" **admin** settings section to set your Aleph Alpha API key.

## Audit log

When the **admin_audit** app is enabled, the app writes these actions to the audit log. On Nextcloud 36 and later, the operation is in the `data.operation` field of the entry.

| Operation | Logged when |
|---|---|
| `integration_alephalpha.admin_config.updated` | An admin changed the Aleph Alpha admin settings. Only the names of the changed settings are logged, never the API key. |
