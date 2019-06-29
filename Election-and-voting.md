In the Mto Dpos implementation, four new operations have been added to all accounts, namely:

Become a validator
Exit the validator
Vote for an account
Cancel voting for an account
Implementing these four operations uses four transaction types to become validators.
Normal transaction type is 0

>`> eth.sendTransaction({from: '0x646ba1fa42eb940aac67103a71e9a908ef484ec3', to: '0x646ba1fa42eb940aac67103a71e9a908ef484ec3', value: 0, type: 1})`

Exit the validator

>`> eth.sendTransaction({from: '0x646ba1fa42eb940aac67103a71e9a908ef484ec3', to: '0x646ba1fa42eb940aac67103a71e9a908ef484ec3', value: 0, type: 2})`

Vote for an account

>`> eth.sendTransaction({from: '0x646ba1fa42eb940aac67103a71e9a908ef484ec3', to: '0x5b76fff970bf8a351c1c9ebfb5e5a9493e956ddd', value: 0, type: 3})`

Cancel voting for an account

>`> eth.sendTransaction({from: '0x646ba1fa42eb940aac67103a71e9a908ef484ec3', to: '0x5b76fff970bf8a351c1c9ebfb5e5a9493e956ddd', value: 0, type: 4})`