# Use case

You want manager to approve every new account before it will be created in AD to save on licenses costs.

You want another approval from responsible person for every new mailbox after account is created to save on licenses costs.

# Issue

When employees’ data is imported from HR then no *AuthZ* workflows are executed as all requests from FIM/MIM Sync submitted to FIM/MIM Service using FIM/MIM MA account bypass authorization stage, thus you can’t put approvals for any requests from FIM/MIM Sync to FIM/MIM Service.

# Solution

## Accounts

In some cases you want to create AD accounts with manager approval (to save some licenses, for example, or when not every person needs an account).

Normally, you can set up authorization workflow and have such an approval for request submitted via FIM/MIM portal.
However, when you have an external source for such a data like HR DB and requests are coming to FIM/MIM Service from FIM/MIM Sync, you cannot have such a policy being applied as all requests from FIM/MIM Sync will bypass authorization stage.

As a solution, you may want to add a boolean attribute `ProvisionToAD` to FIM/MIM Service Schema and change your synchronization rule to be applied only for users with this attribute set to true.

First, create a set `!new users not yet in AD` with `ProvisionToAD` set to true (no users will be in this set until you or someone/something will set this attribute to true).
![](https://github.com/Microsoft/MIMWAL/wiki/images/EMHOL309/img1.png)

