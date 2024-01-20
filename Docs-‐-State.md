### Introduction to States
USSD state help as create pages for users and exaluate the input they choose after.

### Creating USSD States
You just need to run the following command to create a new USSD State.
```bash
php artisan ussd:state AvailableCountriesState
```

If the state should be the first state, you can use the init option
```bash
php artisan ussd:state WelcomeState --init
```

### Working with USSD States
States should have a render function that returns a USSD menu. You can use attributes to indicate the transitioning from one state to the other. Most of the transitioning Attributes allows you to define a callback that should be run before performing the transitioning.

```php
<?php

namespace App\Ussd\States;

use App\Models\Customer;
use Sparors\Ussd\Attributes\Transition;
use Sparors\Ussd\Contracts\State;
use Sparors\Ussd\Decisions\Equal;
use Sparors\Ussd\Decisions\Fallback;
use Sparors\Ussd\Menu;


#[Transition(RegisterState::class, new Equal(1), [self::class, 'callback'])]
#[Transition(HelplineState::class, new Fallback())]
class WelcomeState implements State
{
    public function render(): Menu
    {
        return Menu::build()
            ->line('Banc')
            ->listing([
                'Register',
                'Helpline',
            ])
            ->text('Powered by Sparors');
    }

    public function callback(Record $record): void
    {
        $details = Customer::query()
            ->where('phone_number', $context->get('phone_number'))
            ->latest()
            ->first();

        $record->set('details', $details);
    }
}
```