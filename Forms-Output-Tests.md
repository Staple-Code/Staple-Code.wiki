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

<div class="form-group">
	<label class="control-label">First Name <small>(Required)</small></label>
	<input type="text" id="fname" name="fname" value="" class="form_required form-control">
</div>
<div class="form-group">
	<label class="control-label">Last Name</label>
	<input type="text" id="lname" name="lname" value="" class="form-control">
</div>
<div class="form-group">
	<label class="control-label">Your Biography</label>
	<textarea rows="5" cols="40" id="bio" name="bio" class="form-control"></textarea>
</div>
<div class="form-group">
	<label class="control-label">Year of Birth <small>(Required)</small></label>
	<select name="birthyear" id="birthyear" class="form_required form-control">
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
<div class="form-group">
	<label class="control-label">I need to add a spouse:</label>
	<div class="form_radio" id="spouse_0_div">
		<input type="radio" name="spouse" id="spouse_0" value="0">
		<label for="spouse_0">Yes</label>
	</div>
	<div class="form_radio" id="spouse_1_div">
		<input type="radio" name="spouse" id="spouse_1" value="1" checked>
		<label for="spouse_1">No</label>
	</div>
</div>
<div class="form-group">	<input type="submit" id="send" name="send" value="Send Query" class="btn">
</div>

<div class="form-group">	<input type="hidden" id="ident" name="ident" value="f210610c55ed4fd810fa47e227d79994da">

</div>
</div>
</form>
```