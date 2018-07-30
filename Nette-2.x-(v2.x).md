# Nette 
### neon config
```neon
parameters:
	shippers:
		cz:
			personal:
				endHour: 16
				endMinute: 00
				weekend: false
				deliveryTime: 0
			PPL:
				endHour: 12
				endMinute: 30
				weekend: false
				deliveryTime: 1
		sk:
			personal:
				endHour: 16
				endMinute: 00
				weekend: false
				deliveryTime: 0
			PPL:
				endHour: 12
				endMinute: 30
				weekend: false
				deliveryTime: 2
	work:
		start:
			hour: 8
			minute: 0
		end:
			hour: 16
			minute: 30
		weekend: false

extensions:
	shippers: Galek\Utils\Calendar\DI\Extension

shippers:
	cz:
		country: CzechRepublic
		shippers: %shippers.cz%
		work: %work%
	sk:
		country: Slovakia
		shippers: %shippers.sk%
		work: %work%
```

### Usage
```php
class HomepagePresenter
{
    /** @param Galek\Utils\Calendar\Configuration\CalendarManager @inject */
    public $calendarManager;


    public function renderDefault()
    {
        $shipper = $configuration->getShipper('cz', 'Geis');
        $this->template->deliveryDate = $shipper->getDate();
    }
}
```