# Solutions

| Problem/Task | Solution |
| -------------|----------|
|Focus InputElement from ViewModel | [FocusChildBehavior](##FocusChildBehavior) |

## EventCommand

## FilterKeyCommandAction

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
