Key to understand all props and design: [Send API reference](https://developers.facebook.com/docs/messenger-platform/reference/send-api). Please use it as a kind of cascade - if something is not described here, refer to the Send API docs. If something fails, it's likely that you could violate Send API requirements.

## Block

`Block` is used to group elements. Blocks can be nested. Components in `Block` will be rendered in the order they are declared.

    <Block>
        <Text>Hello</Text>
        <Text>How are you</Text>
    </Block>

## Text

Simple text message. It's children is a message to be send. You can insert a variable just like in React (in curly braces. Accepts `QuickReplies` (with `QuickReply` as children)

## GenericTemplate

Accepts `imageAspectRatio` and `sharable` props. Accepts `GenericTemplate.Element` and `QuickReplies` children. Each element accepts `defaultAction` prop and `Title` (`GenericTemplate.Title` and so on), `Subtitle` and `Image` children. `Image` accepts `url` prop.

Take a look at List template below. Markup is very similar.

## ButtonTemplate

Accepts `text` prop and `Button`s as children (up to three).

## QuickReplies, QuickReply

`QuickReply` button has to be wrapped in `QuickReplies` that accepts no props. `QuickReply` in chatblocks 1.0.5 accepts only payload prop. Take a look at Projects / Backlog, because it will be fixed.

## Button

Can be a child of different templates (Media, List, Button, Generic template). Accepts props: `type` (optional for URL and Postback buttons), `url`, `payload`, `shareContents`, `paymentSummary`, `priceList`, `gameMetadata`, `messengerExtensions`, `webviewHeightRatio`, `fallbackURL`.

`<Button url='http://chatblocks.net'>Title</Button>`

## MediaTemplate

Accepts `url` or `attachmentId` prop. Can have `QuickReplies` and `Button` children.

## ListTemplate

Accepts `topElementStyle` and `sharable` props. 

It has to have `Element` children. `Button` and `QuickReplies` is optional. `Element` can consist of `Image`, `Title`, `Subtitle` and `Buttons`. It also accepts `defaultAction` prop. Image accepts `url` prop.

    <ListTemplate.ListTemplate>
        <ListTemplate.Element>
            <ListTemplate.Image url="http://image.com/image.jpg"/>
            <ListTemplate.Title>Prestigious pizza</ListTemplate.Title>
            <ListTemplate.Subtitle>$10.99</ListTemplate.Subtitle>
            <Button url="http://chatblocks.net">Order</Button>
            <Button type="element_share" />
        </ListTemplate.Element>
        <ListTemplate.Element>
            <ListTemplate.Image url="http://image.com/image.jpg"/>
            <ListTemplate.Title>Perfect pasta</ListTemplate.Title>
            <ListTemplate.Subtitle>$11.99</ListTemplate.Subtitle>
            <Button url="http://chatblocks.net">Order</Button>
        </ListTemplate.Element>
        <ListTemplate.Element>
            <ListTemplate.Image url="http://image.com/image.jpg"/>
            <ListTemplate.Title>Lazy lasagne</ListTemplate.Title>
            <ListTemplate.Subtitle>$12.99</ListTemplate.Subtitle>
            <Button url="http://chatblocks.net">Order</Button>
        </ListTemplate.Element>
        <ListTemplate.Element>
            <ListTemplate.Image url="http://image.com/image.jpg"/>
            <ListTemplate.Title>Big bigos</ListTemplate.Title>
            <ListTemplate.Subtitle>$99.99</ListTemplate.Subtitle>
            <Button url="http://chatblocks.net">Order</Button>
        </ListTemplate.Element>
        <QuickReplies>
            <QuickReply payload="MENU">Reservation</QuickReply>
        </QuickReplies>
        <Button url="http://menu.com">See our menu</Button>
    </ListTemplate.ListTemplate>

## MarkSeen

Marks messages as seen. Usage: `<MarkSeen />`

## TypingOn

Shows typing indicator. If you won't send TypingOff, it will hide after 20s. Usage: `<TypingOn />`

## TypingOff

Stops typing indicator.