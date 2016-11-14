## Installation

1. Install the package via composer:
    ```shell
    composer require rinvex/authy
    ```

2. If you don't have the following lines already, add it to your `config/services.php` file, before the end of the array:

    ```php
    'authy' => [
        'mode' => env('AUTHY_MODE'),
        'keys' => [
            'production' => env('AUTHY_PRODUCTION_KEY'),
            'sandbox' => env('AUTHY_SANDBOX_KEY'),
        ],
    ],
    ```

3. If you haven't already: Register an [Authy](https://www.authy.com) account -> Sign in -> Access [dashboard](https://dashboard.authy.com) -> Create new application -> Copy your API keys (you've two keys, one for production & another for testing/sandbox)

4. If you don't have the following lines already, add it to your project's `.env` file, at the end:

    ```ini
    AUTHY_MODE=production
    AUTHY_PRODUCTION_KEY=AuthyProductionKeyHere
    AUTHY_SANDBOX_KEY=AuthySandboxKeyHere
    ```

    > **Note:** make sure to replace `AuthyProductionKeyHere` & `AuthySandboxKeyHere` with your keys from the previous step.


5. Done! You can refer to [Usage](#usage) again.
