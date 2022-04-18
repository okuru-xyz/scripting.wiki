`config(*kwargs)`:
- Each arg goes into the index of the one before.
- Ex: `config('Account', 'Account Token')` would be the same as: `config['Account']['Account Token']` or, `config.get('Account').get('Account Token')`