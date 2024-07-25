# Solutions

| Problem/Task | Solution |
| -------------|----------|
|Focus InputElement from ViewModel | [FocusChildBehavior](##FocusChildBehavior) |
|Map Key to Command | [FilterKeyCommandAction](##FilterKeyCommandAction) |
|maps command to event | [EventCommand](##EventCommand)|
|specify 2 brushes at once|[LightDarkBrushExtension](##LightDarkBrushExtension)|
|switch between light/dark mode|[DarkMode](##DarkMode)[LightDarkBrushExtension](##LightDarkBrushExtension)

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