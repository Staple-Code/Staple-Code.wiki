## Current Test Form Code

    $form = new Form('testform');
        $form->setAction('/test/form')
            ->setMethod("GET")
            ->addField(TextElement::Create('fname','First Name')
                ->setRequired()
                ->addValidator(new LengthValidator(10,5)))
            ->addField(new TextElement('lname','Last Name'))

            ->addField(TextareaElement::Create('bio','Your Biography')
                ->setRows(5)
                ->setCols(40)
                ->addValidator(new LengthValidator(5,5000)))
            ->addField(
                SelectElement::Create('birthyear','Year of Birth')
                    ->setRequired()
                    ->addOptionsArray(array('','1994','1995','1996','1997','1998','1999','2000'),true)
                    ->addValidator(new InArrayValidator(array('','1994','1995','1996','1997','1998','1999','2000')))
            )
            ->addField(RadioElement::Create('spouse','I need to add a spouse:')
                ->addButtonsArray(array('Yes','No'))
                ->setValue(1)
                ->addValidator(new EqualValidator('Yes'))
            )
            ->addField(new SubmitElement('send','Send Query'));

## Foundation View Adapter Output

```

<form name="testform" id="testform_form" action="/test/form" method="GET">
<div id="testform_div">

<div class="row">
<div class="small-12 columns">
<label for="fname"><b>First Name</b> <small>(<i>Required</i>)</small></label>
</div>
<div class="small-12 columns">
	<input type="text" id="fname" name="fname" value="" class="form_required">
</div>
</div>

<div class="row">
<div class="small-12 columns">
<label for="lname">Last Name</label>
</div>
<div class="small-12 columns">
	<input type="text" id="lname" name="lname" value="">
</div>
</div>
<div class="row">
<div class="small-12 columns">
<label for="bio">Your Biography</label>
</div>
<div class="small-12 columns">
	<textarea rows="5" cols="40" id="bio" name="bio"></textarea>
</div>
</div>
<div class="row">
<div class="small-12 columns">
<label for="birthyear"><b>Year of Birth</b> <small>(<i>Required</i>)</small></label>
</div>
<div class="small-12 columns">
	<select name="birthyear" id="birthyear" class="form_required">
		<option value=""></option>
		<option value="1994">1994</option>
		<option value="1995">1995</option>
		<option value="1996">1996</option>
		<option value="1997">1997</option>
		<option value="1998">1998</option>
		<option value="1999">1999</option>
		<option value="2000">2000</option>
	</select>
</div>
</div>
<div  class="row">
<div class="small-12 columns">
<label for="spouse">I need to add a spouse:</label>
</div>
<div class="small-12 columns">
	<div class="form_radio" id="spouse_0_div">
		<input type="radio" name="spouse" id="spouse_0" value="0" class="row">
		<label for="spouse_0">Yes</label>
	</div>
	<div class="form_radio" id="spouse_1_div">
		<input type="radio" name="spouse" id="spouse_1" value="1" checked class="row">
		<label for="spouse_1">No</label>
	</div>
</div>
</div>
<div class="row"><div class="small-12 columns">	<input type="submit" id="send" name="send" value="Send Query" class="button">
</div></div>
<div class="row hide">
<div class="small-12 columns">
	<input type="hidden" id="ident" name="ident" value="c471f9e0b6f02e8218fcf1ea7988d226">
</div>
</div>

</div>
</form>
```