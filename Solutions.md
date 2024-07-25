# Solutions

| Problem/Task | Solution |
| -------------|----------|
|Focus InputElement from ViewModel | [FocusChildBehavior](##FocusChildBehavior) |
|Map Key to Command | [FilterKeyCommandAction](##FilterKeyCommandAction) |
|maps command to event | [EventCommand](##EventCommand)|
|specify 2 brushes at once|[LightDarkBrushExtension](##LightDarkBrushExtension)|
|switch between light/dark mode|[DarkMode](##DarkMode) / [LightDarkBrushExtension](##LightDarkBrushExtension)
|specify behaviors in style|[BehaviorCollection](##BehaviorCollection)
|align center or left|[CenterOrLeftAlignmentBehavior](##CenterOrLeftAlignmentBehavior)
## EventCommand

Simple wrapper that maps a command to an event. 

Used to create alternative communication channel from ViewModel to View.
or in other words to send a notification from ViewModel to the View (or a Behavior).
Similar to `INotifyPropertyChanged`

How it is used: 
The view (or a behavior) binds the `Command` property to a command in the ViewModel and can attach an event handler to the `ExecuteEvent` event.

Used by: [FocusChildBehavior](##FocusChildBehavior)

###### View/Behavior:
```csharp
void Init() {
    var ec = new EventCommand();
    ec.Command = DataContext.ViewCommand;
    ec.ExecuteEvent+=OnCommand;
}
private void OnCommand(object sender, EventArgs e) {
    
}
```
###### ViewModel:
```csharp
public class MyViewModel : AViewModelBase {

    public EventCommand ViewCommand { get; } = new();

    void SampleInvokeCommand() {
        ViewCommand.Execute(nameof(MyString));
    }
}
```

## FilterKeyCommandAction

```xaml
<TextBox>
    <b:Interaction.Triggers>
        <b:EventTrigger EventName="LostFocus">
            <b:InvokeCommandAction Command="{Binding EndRenameAction}" />
        </b:EventTrigger>
        <b:EventTrigger EventName="KeyDown">
            <f:FilterKeyCommandAction TriggerKey="Enter" Command="{Binding EndEditAction}" />
            <f:FilterKeyCommandAction TriggerKey="Escape" Command="{Binding EndEditAction}" CommandParameter="Cancel"/>
        </b:EventTrigger>
    </b:Interaction.Triggers>
</TextBox>
```
## FocusChildBehavior

How to focus 'MyStringTextBox' from 'MyViewModel'?

The ViewModel does not need to know anything about the view. It works via the binding path

The solution is to find the first element in visual tree which have a binding to "MyString". 

```xaml
<Grid DataContext="{MyViewModel}">
    <b:Interaction.Behaviors>
        <framework:FocusChildCommandBehavior Command="{Binding FocusChildCommand}"/>
    </b:Interaction.Behaviors>
    <TextBox x:Name="MyStringTextBox " Text="{Binding MyString}"/>
</Grid>
```
```csharp
public  class MyViewModel : AViewModelBase {

   public string MyString{ get => GetValue<string>(); set => SetValue(value); }

   public EventCommand FocusChildCommand { get; } = new();

    void SampleSetFocusToMyStringTextBox() {
        FocusChildCommand.Execute(nameof(MyString));
    }
}
```
Tags: focus, viewmodel, behavior

## LightDarkBrushExtension

```XAML
<Window p:DarkMode.IsEnabled="True">
    <TextBlock 
        Background="{p:LightDarkBrush White, Black}"
        Foreground="{p:LightDarkBrush Black, White}" 
    />
</Window>
```
To specify only the dark brush und keep light brush untouched use
`{p:LightDarkBrush {x:null}, Black}` or shorter `{p:LightDarkBrush Black}`

Alt name: BiBrush

Tags: dark-mode, theme-switch

## DarkMode

DarkMode is a simple attached property. Usage `p:DarkMode.IsEnabled="True"`

```XAML
<Window p:DarkMode.IsEnabled="True">
```

Tags: dark-mode, theme-switch

## BehaviorCollection

##### Does not work:
```XAML
<Setter Property="b:Interaction.Behaviors">
    <Setter.Value>
        <b:BehaviorCollection>
            <my:MyBehavior>
        </b:BehaviorCollection>
    </Setter.Value>
</Setter>
```
Due to limitations in Microsoft.Xaml.Behaviors we have to find a workaround to define Behaviors in a Style.  
a) we need a new collection for Behaviors because `BehaviorCollection` has no public constructur (why ever)  
b) we need a new attached property that accepts the new collection

The new attached  property `p:Interaction.Behaviors` will add all behaviors definied in the new class `p.BehaviorCollection` to the
`i:Interaction.Behaviors` attached property. This is crazy, but this is what happens when classes are designed too restrictively.

```XAML
<Style>
    <Setter Property="p:Interaction.Behaviors">
        <Setter.Value>
            <p:BehaviorCollection>
                <p:CenterOrLeftAlignmentBehavior/>
            </p:BehaviorCollection>
        </Setter.Value>
    </Setter>
</Style>
```
Tags: 

## CenterOrLeftAlignmentBehavior

Do yoy need to center content, but if the content is too large, left AND right is trimmed? 
Then the `ContentAlignment` should switch from `Center` to `Left`.

```xaml
<Button MaxWidth="100">
    <b:Interaction.Behaviors>
        <bex:CenterOrLeftAlignmentBehavior/>
    </b:Interaction.Behaviors>
</Button>
```