# SurfacePHP Charts

Native bar and line charts. Install `surfacephp/charts` from a private Composer repository
and rebuild your native app. The package selects the NSH `charts`
feature through Composer metadata. It requires a feature-aware SurfacePHP SDK.

```php
use Surface\Charts\Charts;

Charts::bar('sales', [['month' => 'Jan', 'total' => 12]], 'month', 'total');
```

Rows are JSON objects. Use numeric measures. Charts::plot accepts custom NSH plot children for more complex charts.

Use the returned node in your SurfacePHP component tree.
