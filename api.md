# おまじない

まずはおまじない。

やっていることはおおまかに次のような内容だと思われる。

1. Fusionのプロセスをつかまえる
2. UI/現在の図面/現在の図面の要素/現在の図面のスケッチ、をつかまえる

```py
import adsk.core, traceback

def run(context):
    ui = None
    try:
        #おまじない
        app = adsk.core.Application.get()
        ui  = app.userInterface
        product = app.activeProduct
        design = adsk.fusion.Design.cast(product)
        rootComp = design.rootComponent
        sketches = rootComp.sketches

    except:
        if ui:
            ui.messageBox('Failed:\n{}'.format(traceback.format_exc()))
```
