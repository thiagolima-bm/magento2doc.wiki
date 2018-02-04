Neste tópico abordaremos como utilizar o injetor de dependências. Leia este artigo, caso você ainda não saiba o que é [o injetor de dependências](https://github.com/thiagolima-bm/magento2doc/wiki/O-injetor-de-depend%C3%AAncias-di.xml).

- [`<preference>`](#preference)
- [`<type>`](#type)
- [`<virtualType>`](#virtual-type)

### Preference
Vastamente utilizado para setar as interfaces.
exemplo vendor/magento/module-catalog/etc/di.xml:8 :
```
    <preference for="Magento\Catalog\Api\Data\ProductInterface" type="Magento\Catalog\Model\Product" />
```

> É totalmente desencorajado utilizar preference para classes do core.
>
> exmplo:
> ```xml
>    <preference for="Vendor\CustomModule\Model\Product" type="Magento\Catalog\Model\Product" />
> ```

### Type

Além de servir como injetor de argumentos, também é muito utilizado para setar plugins
exemplo vendor/magento/module-catalog/etc/di.xml:226 :

```xml
<type name="Magento\Store\Model\ResourceModel\Website">
        <plugin name="priceIndexerOnWebsiteDelete" type="Magento\Catalog\Model\Indexer\Product\Price\Plugin\Website"/>
</type>
```

### Virtual Type