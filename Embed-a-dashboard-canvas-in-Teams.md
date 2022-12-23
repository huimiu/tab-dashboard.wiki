## Widget Abstraction

To simplify the development of a widget, the TeamsFx provides a `Widget` class 
for developers to inherit to quickly implement a widget that meets their needs without pay too much attention to how to implement the widget layout.

Below is the definition of the widget class.

```ts
export abstract class Widget<T> extends Component<{}, { data?: T | void }> {
  constructor(props: any) {
    super(props);
    this.state = {
      data: undefined,
    };
  }

  /**
   * This method is invoked immediately after a component is mounted.
   * It's a good place to fetch data from server.
   */
  async componentDidMount() {
    this.setState({ data: await this.getData() });
  }

  /**
   * Define your widget layout, you can edit the code here to customize your widget.
   */
  render() {
    return (
      <div style={widgetStyles()}>
        {this.headerContent() && (
          <div style={headerStyles()}>{this.headerContent()}</div>
        )}
        {this.bodyContent() && <div>{this.bodyContent()}</div>}
        {this.footerContent() && <div>{this.footerContent()}</div>}
      </div>
    );
  }

  /**
   * Get data required by the widget, you can get data from a api call or static data stored in a file. Override this method according to your needs.
   * @returns data for the widget
   */
  protected async getData(): Promise<T> {
    return new Promise<T>(() => {});
  }

  /**
   * Override this method to customize the widget header.
   * @returns JSX component for the widget body
   */
  protected headerContent(): JSX.Element | undefined {
    return undefined;
  }

  /**
   * Override this method to customize the widget body.
   * @returns JSX component for the widget body
   */
  protected bodyContent(): JSX.Element | undefined {
    return undefined;
  }

  /**
   * Override this method to customize the widget footer.
   * @returns react node for the widget footer
   */
  protected footerContent(): JSX.Element | undefined {
    return undefined;
  }
}
```

- `constructor()`: assigns the initial `this.state`, and call the constructor of the super class `React.Component`.
- `componentDidMount()`: This method will be invoked after the component is mounted. This method assigns a value to the `data` property of the state by calling the `getData` method which can be overridden in classes that inherit from widgets.
- `render()`: This method will be called each time an update happens. We defined the basic layout of the widget in this method.
- `getData()`: This method can be used to get the data needed by the widget, and the value returned by this method will be set to `this.state.data`.
- `headerContent()`: This method is used to define what the widget header will look like. You can choose to override this method to customize a widget or not, if not, the widget will not have a header.
- `bodyContent()`: This method is used to define what the widget body will look like. You can choose to override this method to customize a widget or not, if not, the widget will not have a body.
- `footerContent()`: This method is used to define what the widget footer will look like. You can choose to override this method to customize a widget or not, if not, the widget will not have a footer.

## Customize the Widget
Since the widget class provides some methods that can be overridden to customize the widget, you can customize the widget by overriding these methods.

- Override `headerContent()`、`bodyContent()`、`footerContent()` to customize the widget.

```ts
export class NewsWidget extends Widget<ListModel[]> {

    headerContent(): JSX.Element | undefined {
        return (
            <div style={headerContentStyle()}>
                <News28Regular />
                <Text style={headerTextStyle()}>Your News</Text>
                <Button icon={<MoreHorizontal32Regular />} appearance="transparent" />
            </div>
        );
    }

    bodyContent(): JSX.Element | undefined {
        return (
            <div style={contentLayoutStyle()}>
                <Image src="image.svg" style={imageStyle()} />
                <Text style={titleStyle()}>Lorem Ipsum Dolor</Text>
                <Text style={descStyle()}>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Enim, elementum sed</Text>
            </div>
        );
    }

    footerContent(): JSX.Element | undefined {
        return (
            <Button
                appearance="transparent"
                icon={<ArrowRight16Filled />}
                iconPosition="after"
                size="small"
                style={footerButtonStyle()}
                onClick={() => { }} // navigate to detailed page
            >
                View details
            </Button>
        );
    }
}
```

![image](https://user-images.githubusercontent.com/107838226/209327297-bbcc62fd-9ec1-4a4e-88af-f408085634aa.png)


- Override`bodyContent()`、`footerContent()` to customize the widget.

```ts
export class NewsWidget extends Widget<ListModel[]> {

    bodyContent(): JSX.Element | undefined {
        return (
            <div style={contentLayoutStyle()}>
                <Image src="image.svg" style={imageStyle()} />
                <Text style={titleStyle()}>Lorem Ipsum Dolor</Text>
                <Text style={descStyle()}>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Enim, elementum sed</Text>
            </div>
        );
    }

    footerContent(): JSX.Element | undefined {
        return (
            <Button
                appearance="transparent"
                icon={<ArrowRight16Filled />}
                iconPosition="after"
                size="small"
                style={footerButtonStyle()}
                onClick={() => { }} // navigate to detailed page
            >
                View details
            </Button>
        );
    }
}
```

![image](https://user-images.githubusercontent.com/107838226/209326796-69fa92a6-0582-4ddb-bb1c-8383ac805433.png)


- Override`bodyContent()` to customize the widget.
```ts
export class NewsWidget extends Widget<ListModel[]> {

    bodyContent(): JSX.Element | undefined {
        return (
            <div style={contentLayoutStyle()}>
                <Image src="image.svg" style={imageStyle()} />
                <Text style={titleStyle()}>Lorem Ipsum Dolor</Text>
                <Text style={descStyle()}>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Enim, elementum sed</Text>
            </div>
        );
    }

}
```

![image](https://user-images.githubusercontent.com/107838226/209326667-e88e000f-04c5-48e6-a976-b6e40237a9ad.png)

