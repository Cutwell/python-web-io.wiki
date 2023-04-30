`input()` and `print()` both support the `magic` keyword argument.

For `input()`, `magic` sets the `type` of the input html element, e.g.: 
```python
# Regular text input, but masking input characters, since the `password` type input is for sensitive content
input("Enter your password", magic='password')
```

```html
<label>Enter your password</label>
<input type='password'>
```

For `print()`, `magic` sets the element type / tag.
```python
# display some text wrapped in `small` HTML tags
print("This is some subtext, it's not important.", magic='small')
```

```html
<small>This is some subtext, it's not important.</small>
```

```python
# inject a `style` tag into the page.
print("#logo{height: 32px; width: 32px}", magic="style")
```

```html
<style>#logo{height: 32px; width: 32px}</style>
```

```python
# display an image from an external src
# control it's appearence (size, etc.) using the `logo` CSS id
print(
    magic="img",
    attrs={
        "id": "logo",
        "src": "https://cdn2.iconfinder.com/data/icons/activity-5/50/1F3A8-artist-palette-1024.png",
    },
)
```

```html
<img id='logo' src='https://cdn2.iconfinder.com/data/icons/activity-5/50/1F3A8-artist-palette-1024.png'>
```


Valid `magic` values are:
||Magic|Default|
|:---:|:---:|:---:|
|`input()`|`button`, `checkbox`, `color`, `date`, `datetime-local`, `email`, `file`, `image`, `month`, `number`, `password`, `radio`, `range`, `search`, `tel`, `text`, `time`, `url`, `week`|`text`|
|`print()`|`style`, `img`, `address`, `footer`, `aside`, `header`, `h1..6`, `blockquote`, `p`, `b`, `abbr`, `code`, `em`, `i`, `mark`, `q`, `s`, `small`, `span`, `strong`, |`p`|

Note: this list is non-exhaustive, as any input `type` or HTML `tag` is supported.

## Attributes
Input element HTML attributes, such as form restrictions, CSS `id` and `class`, etc., can be set using a dictionary input, e.g.:

```python
# return a number between 1-100
input("Pick a number between 1-100", magic='range', attrs={'min': 0, 'max': 100})
```

```html
<label>Pick a number between 1-100</label>
<input type='range' min=0 max=100>
```

```python
# return a phone number, with client side validation for a correct pattern
input("Enter your telephone number", magic='tel', attrs={'pattern': "[0-9]{3}-[0-9]{2}-[0-9]{3}"})
```

```html
<label>Enter your telephone number</label>
<input type='tel' pattern=[0-9]{3}-[0-9]{2}-[0-9]{3}>
```

## Options
For `magic` input types such as `button`, `radio` and `checkbox`, multiple inputs can be rendered at once. This is an optional argument for all inputs, but will only have an effect for these listed input types.

`button` and `radio` inputs can return a single option, or `None`, e.g.:
```python
# display 2 buttons
# return the selected option (or None if `submit` button pressed instead)
input("Do you like watermelon?", magic='button', options=['yes', 'no'])
```

```html
<label>Do you like watermelon?</label>
<input type='submit' value='yes'> <input type='button' value='no'>
```

`checkbox` inputs can return any combination of options, or `None`, e.g.:
```python
# display 2 checkbox options
# if more than 1 item selected, return selected items as a list (or None if `submit` button pressed instead)
input("Which Sci-fi series do you like?", magic='checkbox', options=['star wars', 'star trek'])
```

```html
<label>Which Sci-fi series do you like?</label>
<input type='checkbox' value='star wars'> <input type='checkbox' value='star trek'>
```

If an input is required (e.g.: `None` is not acceptable), set the `required` attribute, which will prevent form submission until an option is selected. E.g.:
```python
# display radio options (only 1 can be selected)
# return the selected option (`required` is set, so an option must be selected)
# if `submit` is pressed, the form will prompt the user to make a selection before being allowed to submit
input("What's your thoughts on Marmite?", magic='radio', options=['love it', 'hate it'], attrs={'required': True})
```

```html
<label>What's your thoughts on Marmite?</label>
<input type='radio' value='love it' required> <input type='radio' value='hate it' required>
```
