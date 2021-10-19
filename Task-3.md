Task 3

* CartService модифицирован, в него перенесены методы getProducts, addProduct, removeProduct, increaseQuantity/decreaseQuantity, changeQuantity, removeAllProducts, updateCartData. Сервис хранит в себе поля isEmptyCart, cartProducts, totalQuantity, totalSumю
* Созданы сервисы ConfigOptionsService, ConstantsService, GeneratorService, LocalStorageService.
* Восстановлен компонент FirstComponent (был ранее переименован в ProductComponent), в него внедрены сервисы из п.2. Использован декоратор @Optional
* Создана директива CatDirective, которая меняет текст товара на котика. Использованы ElementRef и Renderer2.

![](https://github.com/sova-nn/shop/blob/master/wiki_images/Task-3.gif)


