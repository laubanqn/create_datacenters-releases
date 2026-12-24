# API: apps y ajustes de otros mods

Cualquier mod de NeoForge 1.21.1 puede agregar apps al escritorio de la PC (desde la 2.5) y [ajustes a la app de Administración](#5-ajustes) (desde la 2.6; no hace falta tener una app). Una app tiene dos partes:

- **Cliente**: una clase que extiende `AddonApp` y dibuja la ventana.
- **Servidor** (opcional): un `PcAppHandler` que responde los pedidos de la app, cobra y paga DataCoins.

No hace falta crear paquetes de red: la API ya los trae. Las apps nuevas funcionan como las demás: los operadores las apagan en Administración → Apps, y cada jugador les cambia el ícono o las oculta en Personalizar.

## 1. Dependencia

`build.gradle`:

```groovy
repositories {
    exclusiveContent {
        forRepository {
            ivy {
                url = 'https://github.com/laubanqn/create_datacenters-releases/releases/download'
                patternLayout { artifact 'v[revision]/[module]-1.21.1-[revision].[ext]' }
                metadataSources { artifact() }
            }
        }
        filter { includeGroup 'laubanqn' }
    }
}

dependencies {
    compileOnly 'laubanqn:create_datacenters:2.6'
}
```

Para probarlo con `runClient`, poné también los jars de Create y de este mod en `run/mods`.

`neoforge.mods.toml`:

```toml
[[dependencies.cookiemod]]
    modId="create_datacenters"
    type="required"
    versionRange="[2.6,)"
    ordering="AFTER"
    side="BOTH"
```

## 2. Registro

```java
@Mod("cookiemod")
public class CookieMod {
    public CookieMod(IEventBus modBus) {
        CookieServer.register(); // en los dos lados
    }
}

@Mod(value = "cookiemod", dist = Dist.CLIENT)
public class CookieModClient {
    public CookieModClient(IEventBus modBus) {
        CookieApp.register(); // solo en el cliente
    }
}
```

Si tu mod también funciona sin Create: Data Centers, usá `type="optional"` y registrá solo si `ModList.get().isLoaded("create_datacenters")`. Las clases que usan la API tienen que estar separadas del resto.

## 3. Servidor

```java
public final class CookieServer implements PcAppHandler {
    public static final ResourceLocation ID = ResourceLocation.fromNamespaceAndPath("cookiemod", "cookies");
    /** En DC. Se cambia en Administración, pestaña Mods. */
    public static final PcSetting PRICE = PcSetting.number(ResourceLocation.fromNamespaceAndPath("cookiemod", "price"), 5, 0, 1000, 0.5);
    public static final PcSetting SELLING = PcSetting.toggle(ResourceLocation.fromNamespaceAndPath("cookiemod", "selling"), true);

    public static void register() {
        PRICE.register();
        SELLING.register();
        PcApi.registerApp(ID, new CookieServer());
    }

    @Override
    public void handle(PcAppRequest request) {
        long price = Math.round(PRICE.get() * 100); // centavos
        if (request.action().equals("buy")) {
            int count = Math.clamp(request.args().getInt("count"), 1, 64);
            if (!SELLING.isOn()) {
                request.message(false, "The shop is closed.");
            } else if (request.charge(price * count, "Cookies x" + count)) {
                request.player().getInventory().placeItemBackInInventory(new ItemStack(Items.COOKIE, count));
                request.message(true, "Enjoy your cookies!");
            } else {
                request.message(false, "You cannot pay for that.");
            }
        }
        request.reply().putLong("price", price);
        request.reply().putInt("owned", request.player().getInventory().countItem(Items.COOKIE));
    }

    @Override
    public int badge(ServerPlayer player) { // opcional: insignia verde en el ícono
        return player.getInventory().countItem(Items.COOKIE);
    }
}
```

`handle` corre en el hilo del servidor. Antes de llamarlo ya se comprobó que el jugador está al lado de una PC conectada, que puede usarla y que la app no está apagada. **Los argumentos los manda la computadora del jugador: validalos siempre** (por eso el `Math.clamp`).

| `PcAppRequest` | |
|---|---|
| `player()`, `server()`, `pc()`, `operator()` | quién pide, desde qué PC y si es operador |
| `action()`, `args()` | qué pide y con qué datos |
| `reply()` | la respuesta que recibe la app |
| `message(ok, texto, args...)` | mensaje en la barra de tareas (texto o clave de traducción) |
| `balance()`, `charge(centavos, nota)`, `pay(centavos, nota)` | la billetera del jugador; la nota sale en su historial |

Fuera de una app, `PcApi.balance`, `PcApi.charge` y `PcApi.pay` hacen lo mismo con cualquier jugador. `pay` crea dinero nuevo y cuenta para la inflación.

## 4. Cliente

```java
public class CookieApp extends AddonApp {
    private long price;
    private int owned;

    public static void register() {
        PcApiClient.registerApp(CookieServer.ID, CookieApp::new);
    }

    public CookieApp(PcScreen screen, ResourceLocation id) {
        super(screen, id);
    }

    @Override
    public ItemStack icon() {
        return new ItemStack(Items.COOKIE);
    }

    @Override
    public void onOpen() {
        request("open");
    }

    @Override
    protected void onReply(String action, CompoundTag reply) {
        price = reply.getLong("price");
        owned = reply.getInt("owned");
    }

    @Override
    public void render(GuiGraphics g, int mouseX, int mouseY, float partialTick) {
        text(g, Component.literal("You have " + owned + " cookies"), x + 8, y + 8, PcScreen.TEXT);
        text(g, Component.literal("Price: " + money(price)), x + 8, y + 20, PcScreen.TEXT_DIM);
        screen.button(g, mouseX, mouseY, x + 8, y + 34, 80, 14, Component.literal("Buy 4"), screen.balance() >= price * 4, () -> {
            CompoundTag args = new CompoundTag();
            args.putInt("count", 4);
            request("buy", args);
        });
    }
}
```

El nombre sale de la traducción `pc_app.<mod>.<app>` (acá, `"pc_app.cookiemod.cookies": "Cookies"`).

- **Área**: dibujá dentro de `x, y, w, h`. Cambia con el tamaño de la ventana.
- **Dibujo**: `text`, `clip`, `money`, `screen.button`, `screen.tab`, `screen.clickArea`, `screen.tooltip`, `screen.showToast`. Los botones se declaran en cada cuadro.
- **Campos de texto**: `editBox(...)` o `nameBox(...)` (autocompleta jugadores) dentro de `initWidgets()`.
- **Otros eventos**: `tick`, `onClose`, `mouseClicked`, `mouseScrolled`, `mouseDragged`, `mouseReleased`, `keyPressed`, `charTyped`, `renderOverlay`; y `visible()` para no mostrar el ícono.

## 5. Ajustes

Un `PcSetting` es un valor que los operadores cambian dentro del juego: en Administración → **Mods** o con `/datacenters market set cookiemod:price 7.5`. La pestaña aparece cuando algún mod agrega ajustes, y cada mod tiene su botón para volver a los valores por defecto.

| Tipo | |
|---|---|
| `PcSetting.number(id, defecto, mín, máx, paso)` | número con decimales |
| `PcSetting.integer(id, defecto, mín, máx, paso)` | número entero |
| `PcSetting.toggle(id, defecto)` | sí o no |

Registralo con `.register()` mientras carga el mod y leelo con `get()`, `getInt()` o `isOn()`. El valor siempre llega dentro de los límites.

Textos (todos opcionales):

```json
{
  "pc_settings.cookiemod": "Cookie Mod",
  "pc_setting.cookiemod.price": "Precio de la galletita",
  "pc_setting.cookiemod.price.desc": "En DC, por unidad"
}
```

Antes de registrarlo se le puede agregar:

- `.onChange(s -> ...)`: avisa cuando el valor cambia.
- `.storedIn(leer, guardar)`: usa la configuración de tu mod en vez de la nuestra. Por ejemplo, con un `ModConfigSpec.IntValue`:

```java
PcSetting.integer(ID_LIMITE, 10, 1, 64, 1)
        .storedIn(() -> MyConfig.LIMIT.get(), v -> {
            MyConfig.LIMIT.set((int) v);
            MyConfig.LIMIT.save();
        })
        .register();
```

Sin `storedIn`, los valores se guardan en `config/create_datacenters/addons.json` del servidor. **Son del servidor**: en un cliente conectado, `get()` no da el valor del servidor. Si tu app lo necesita, mandalo en la respuesta, como el precio del ejemplo.

### Listas

Desde la 2.9, un `PcList` agrega una lista de textos que los operadores editan en la misma pestaña (agregar, cambiar, quitar y volver a la original). Tu mod guarda la lista y decide qué acepta:

```java
PcList.register(ResourceLocation.fromNamespaceAndPath("cookiemod", "flavors"), 40, new PcList.Source() {
    public List<PcList.Entry> entries(MinecraftServer server) { ... } // texto y una nota a la derecha (puede ser "")
    public void add(PcAppRequest request, String text) { ... }
    public void remove(PcAppRequest request, String text) { ... }
    public void edit(PcAppRequest request, String text, String newText) { ... }
    public void reset(PcAppRequest request) { ... }
});
```

El 40 es el largo máximo de cada texto. Todo corre en el hilo del servidor y solo para operadores. Contá qué pasó con `request.message(ok, texto)`. El nombre y la descripción se traducen igual que los de un ajuste (`pc_setting.cookiemod.flavors`).

## 6. Eventos

Desde la 2.8, en `NeoForge.EVENT_BUS`:

- `PcBrowseEvent` (servidor): un jugador abre una dirección `.dc` en el navegador de la PC, exista o no el sitio. Tiene `getEntity()` (`ServerPlayer`), `getPc()` y `getDomain()`.
- `PcSearchEvent` (solo cliente): el jugador busca algo en un navegador de la PC, también en el de internet. Tiene `getPc()` y `getText()`. El mod no manda ese texto al servidor.

Desde la 2.10, en el servidor:

- `PcDebtEvent`: un jugador no pudo pagar todo un préstamo o un bono al vencer (puede no estar conectado). Tiene `getServer()`, `getDebtor()`, `getKind()` (`LOAN` o `BOND`), `getId()` y `getOwed()` (centavos que faltan). Por un préstamo se repite cada día de Minecraft hasta que se paga; por un bono sale una vez.
- `PcPurchaseEvent`: un jugador compró en la tienda de la PC. Tiene `getEntity()`, `getItem()`, `getCount()`, `getTotal()` y `addCashback(centavos)`, que le devuelve parte de lo pagado (nunca más que el total).

El addon de raids (carpeta `raids/`) usa los cuatro.

## Límites

- Id de la app (`mod:app`): 40 caracteres. Acción: minúsculas, números y `_`, hasta 23.
- Un pedido lleva hasta 32 KB. Un texto más largo va en la clave `content` (hasta 4 millones de caracteres); en la respuesta, lo mismo desde los 20.000.
- Si el pedido falla o es rechazado, el jugador ve un mensaje y `onReply` no se llama. Los errores del servidor quedan en el log con el id de la app.
- Una app que falla al crearse no aparece, y la PC sigue funcionando. Un error al dibujar cierra el juego, como en cualquier pantalla.

Es API lo que está en `com.createdatacenters.api`, más lo público y protegido de `PcApp` y `PcScreen` nombrado acá. El resto puede cambiar entre versiones.
