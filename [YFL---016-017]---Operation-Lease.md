[YFL - 016/017] - Operation Lease

- **Application**: yoma_fleet
<br/>

***

<br/>
<h2 dir="ltr" style="line-height:1.3800000000000001;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Use Case 01. Create Sales Order with Operation Lease Calculation</span></h2><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Description | Configure the price for Sales Order Line with Product that has subscription template type = Operation lease
-- | --
Preconditions | Select the Lease Type = Operation within Subscription TemplateProduct setup with Subscription Template above Details within Use Case 01 [YFL-018] - Financial Lease Calculation
Trigger | Sales > Create Sales Order > Adding Product with Subscription Template (Type = Operation)
Traceability |  



<ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                After creating sale.order.line.id, select the product_id → inherit yfl_lease_type product_id.subscription_template_id.yfl_lease_type
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    On adding sales.order.line.id form m2m view, check if product_id.sales.subscription.template.lease_type is different to previous line → Return Error Message: “You can’t select Product with different lease type within 1 sales Order” 
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Else: proceed to add new sale.order.line.id
                </span>
            </p>
        </li>
    </ol>
<ol>
<b>CODE</b>: yoma_fleet/models/sale_order.py

```python
    @api.constrains('order_line')
    def check_financial_type(self):
        for rec in self:
            lines = rec.order_line.filtered(lambda l: l.display_type == False)
            for line in lines:
                search_count = lines.mapped('yfl_financial_type')
                if len(set(search_count)) > 1:
                    raise ValidationError('You can’t select Product with different lease type within 1 sales Order')
            vehicle_list = lines.mapped('vehicle_id')
```

</ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Within the sales.order.line.id created, click on Configure button, check yfl_lease_type
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    If yfl_lease_type = financial → follow Use Case 02 [YFL-018] - Financial Lease Calculation
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    If yfl_lease_type = operation → proceed to following step
                </span>
            </p>
        </li>
    </ol>

<ol>
<b>CODE</b>: yoma_subscriptions/views/sale_order_line.xml

```xml
<button string="Configure" 
                name="configure_button" 
                type="object" class="oe_highlight" 
                attrs="{'invisible':[('yfl_financial_type','not in',['financial','operation'])]}"/>
```

<b>CODE</b>: yoma_subscriptions/models/sale_order_line.py

```python
def configure_button(self):
        self.ensure_one()
        sale_order = self.order_id
        opportunity_sale = self.opportunity_sale_id
        action_view = ''
        res_id = False
        if self.yfl_financial_type == 'financial':
            action_view = 'yoma_subscriptions.yfl_financial_lease_wizard_action'
            if self.yfl_financial_lease_id:
                res_id = self.yfl_financial_lease_id.id
        elif self.yfl_financial_type == 'operation':
            action_view = 'yoma_subscriptions.yfl_operation_lease_wizard_action'
            if self.yfl_operation_lease_id:
                res_id = self.yfl_operation_lease_id.id
        action = self.env["ir.actions.act_window"]._for_xml_id(action_view)
        action.update({
            'context': {
                'have_fl_ol': True if res_id else False,
                'show_button': True,
                'default_vehicle_id': self.vehicle_id.id,
                'default_order_line_id': self.id,
                'default_vehicle_model_id': self.vehicle_model_id.id,
                'default_partner_id': self.order_partner_id.id,
                'default_salesman_id': sale_order.user_id.id,
                'default_currency_id': sale_order.pricelist_id.currency_id.id,
                'default_name': opportunity_sale.opportunity_id.name,
                'default_lease_term': opportunity_sale.contract_term,
                'default_vehicle_cost': opportunity_sale.unit_price,
                'default_tenor': opportunity_sale.contract_term,
                'default_asset_cost': opportunity_sale.unit_price,
                'default_state': 'draft'},
            'res_id': res_id
            })
        return action
```

</ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                A form view wizard will be pop up 
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    order_id & order_line_id get from the sales.order.id and sales.order.line.id when button Configure is clicked
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Create yfl_operation_lease.id with state = draft
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    User input following fields vehicle_cost / residual_value / rates / tenor / discount_amount / monthly_payment
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    User click Calculate button 
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Compute the following fields
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        residual_value_amount = vehicle_cost x residual_value
                    </span>
                </p>
            </li>        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        end_nbv = vehicle_cost - residual_value_amount
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        final_price = monthly_payment - discount_amount
                    </span>
                </p>
            </li>
        </ol>
<ol>
<b>CODE</b>: yoma_fleet/models/operation_lease.py

```python
def button_calculate(self):
        self.ensure_one()
        if self.order_id.state != 'cancel':
            self.calculate_value()
            self.calculate_check = True
        else:
            self.unlink()
        return {
            'view_mode': 'form',
            'res_model': self._name,
            'res_id': self.id,
            'type': 'ir.actions.act_window',
            'target': 'new',
            'context': {
                'show_button': True
            }
        }
        
    def calculate_value(self):
        residual_amount = self.vehicle_cost * self.residual_percentage
        end_nbv = self.vehicle_cost - residual_amount
        final_price = self.monthly_payment - self.discount_amount
        self.write({
            'residual_amount': residual_amount,
            'end_nbv': end_nbv,
            'final_price': final_price,
        })
```
</ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    User clicks Save button → sale.order.line.price_unit = yfl_operation_lease.final_price
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Check final_price = monthly_payment - discount_amount is correct → then Save the yfl_operation_lease.id → copy yfl_operation_lease.final_price to  sale.order.line.price_unit 
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        If not → Return Error Message: “You must calculate the FInal Price firstly before Save the Operation Lease model”
                    </span>
                </p>
            </li>
        </ol>
    </ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User Save the Sales Order
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    If user selects Configure button again → change the information
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Update the yfl_operation_lease.id with the information updated when click Save button from the wizard form view
                </span>
            </p>
        </li>
    </ol>
<ol>
<b>CODE<b>:

```python
def save_button(self):
        self.ensure_one()
        if not self.calculate_check:
            raise ValidationError('You must calculate the Final Price firstly before Save the Operation Lease model')
        else:
            self.order_line_id.opportunity_sale_id.write({
                'balance': 100,
                'sale_order_id': self.order_id.id
            })
            self.order_line_id.write({
                'price_unit': self.final_price,
                'yfl_operation_lease_id': self.id,
                'vehicle_id': self.vehicle_id.id,
                })
```

</ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                If the sales.order.line.id state = cancel → delete the related yfl_operation_lease.id
            </span>
        </p>
    </li>
</ol>


***

<h2 dir="ltr" style="line-height:1.3800000000000001;margin-top:18pt;margin-bottom:6pt;">
<span style="font-size:16pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
Use Case 02: Confirm Sales Order with Operation Lease related to Sales Order line
</span>
</h2>
<br />
<div dir="ltr" style="margin-left:0pt;" align="left">

Description | Confirm the Sales Order with Operation Lease → generate the Subscription same as the Odoo base with additional related field
-- | --
Preconditions | Sales Order with Sales Order Line with yfl_ol_id is set
Trigger | Confirm Sales Order

</div>


<ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                When user confirms the sales.order.id → Check on every sales.order.line.id related
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    If yfl_lease_type is not None → check the sales.order.line.id.price_unit if = 0 → Raise Error Message “You have to configure the Lease model for the product &#60;product_id.name&#62; before confirming the Sales Order” → else proceed to confirm the sales.order.id
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Else: proceed to confirm sales.order.id
                </span>
            </p>
        </li>
    </ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Follow the Step 1/2 <b>Use Case 04 [YFL-018] - Financial Lease Calculation</b>
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Update the following within the sale.subscription.line.id generated along with base Odoo function
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_ol_id = sale.order.line.id.yfl_ol_id
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Condition to show yfl_ol_id & yfl_financial_lease_id 
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        If yfl_lease_type = financial → show yfl_financial_lease_id / hide yfl_ol_id
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        If yfl_lease_type = operation → show yfl_ol_id / hide yfl_financial_lease_id
                    </span>
                </p>
            </li>
        </ol>
    </ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                sale.subscription.start_date & sale.subscription.end_date will be input by user
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User can click on the sale.subscription.line.yfl_ol_id to view the model calculation
            </span>
        </p>
    </li>
</ol>


***


<h2 dir="ltr" style="line-height:1.3800000000000001;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Use Case 03: Operation Lease Early Termination</span></h2><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Description | Enable user to create Early Termination from the Subscription with Subscription line of Operation Lease
-- | --
Preconditions | Subscription is running Subscription that has Subscription Line and Operation Lease is set
Trigger |  
Traceability |  

</div>


<ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User clicks on Early Termination button → check sale.subscription.line.lease_type
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    If all of sale.subscription.line.lease_type = financial → follow <b>Use Case 05 [YFL-018] - Financial Lease Calculation</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    If all of sales.subscription.line.lease_type = operation → follow next steps
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Else, Return Error Message: “You can’t create Early Termination for Subscription has different lease types”
                </span>
            </p>
        </li>
    </ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Create new yfl_ol_terminate.id, with yfl_ol_terminate.id.state = draft
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                yfl_ol_terminate.sub_id = sale.subscription.id when click on Early Termination button
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User select vehicle_id which has domain: sales.subscription.line.analytic_account_id = yfl_ol_terminate.sub_id
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Get the sale.subscription.line.id of the vehicle_id selected, insert into sub_line_id
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User input used_percentage, select notice_month and input notice_day, input notice_date → press Calculate button 
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Compute yfl_ol_terminate.usage_duration = yfl_ol_terminate.actual_date - yfl_ol_terminate.date_start → showing in format of xx months xx days
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Compute yfl_ol_terminate.date_end - yfl_ol_terminate.actual_date 
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Insert month result into yfl_ol_terminate.remaining_month
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Insert day result into yfl_ol_terminate.remaining_day
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Compute yfl_ol_terminate.early_amount = ((yfl_ol_terminate.remaining_month x yfl_ol_terminate.monthly_price) x yfl_ol_terminate.used_percentage) + ((yfl_ol_terminate.monthly_price / 30) x yfl_ol_terminate.remaining_day)
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Compute yfl_ol_terminate.notice_penalty = (yfl_ol_terminate.monthly_price x yfl_ol_terminate.notice_month) + ( ( ( yfl_ol_terminate.notice_day*12) / 365 ) x yfl_ol_terminate.monthly_price )
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Compute yfl_ol_terminate.total_amount = iii + iv
                </span>
            </p>
        </li>
    </ol>
<ol>
<b>CODE</b>:

```python
def button_calculate(self):
        self.ensure_one()
        if self.vehicle_id:
            self.sub_line_id = self.subscription_id.recurring_invoice_line_ids.filtered(lambda l: l.vehicle_id == self.vehicle_id)
            self.ol_id = self.sub_line_id.yfl_ol_id.id
            self.calculate_value()
            self.calculate_check = True
            return {
                'view_mode': 'form',
                'res_model': self._name,
                'res_id': self.id,
                'type': 'ir.actions.act_window',
                'target': 'new',
                'context': {
                    'show_button': True,
                }
            }
        else:
            raise ValidationError('You must select Vehicle first')
```

```python
def calculate_value(self):
        if self.date_end:
            compute_remaining_date = relativedelta.relativedelta(self.date_end, self.return_date)
            compute_usage_date = relativedelta.relativedelta(self.return_date, self.date_start)
            usage = f'{compute_usage_date.months + compute_usage_date.years*12} months {compute_usage_date.days} days'
            remaining_months = compute_remaining_date.months + compute_remaining_date.years * 12
            remaining_days = compute_remaining_date.days
            early_amount = (((remaining_months - self.contract_notice_period) * self.monthly_price) * self.used_percentage) + ((self.monthly_price * 12 / 365) * remaining_days * self.used_percentage)
            notice_penalty = (self.monthly_price * eval(self.notice_month)) + (((self.notice_day * 12) / 365)* self.monthly_price)
            self.write({
                'usage': usage,
                'total_amount' : early_amount + notice_penalty,
                'remaining_months' : remaining_months,
                'remaining_days' : remaining_days,
                'early_amount' : early_amount,
                'notice_penalty' : notice_penalty, 
            })
        else:
            raise ValidationError('Please check End Date in Sale Subscription')
```

</ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User clicks Save button
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Check yfl_ol_terminate.total_amount 
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        If yfl_ol_terminate.total_amount calculated as per 6v → Save the record
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        If ylf_ol_terminate.total_amount is not calculated as per 6v → show the Error Message: “The calculation of Total Penalty is not correct, please press Calculate button before Save the OL Termination”
                    </span>
                </p>
            </li>
        </ol>
    </ol>
</ol>
<ol>
<b>CODE</b>:

```python
    def save_button(self):
        self.ensure_one()
        if not self.calculate_check:
            raise ValidationError('The calculation of Total Penalty is not correct, please press Calculate button before Save the OL Termination')
        else:
            self.subscription_id.write({
                'ol_termination_id': self.id
                })
```
</ol>


***

<h2 dir="ltr" style="line-height:1.3800000000000001;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Use Case 04: Generate Invoice for Early Termination&nbsp;</span></h2><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Description | Generate the invoice for early termination and remove the entry with
-- | --
Preconditions | Subscription is runningEarly Termination created for the vehicle
Trigger | User view the Early Termination ReordUser view the Early Termination List view
Customisation |  
Traceability |  

</div>


<ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Create a button Generate Invoice within yfl_ol_terminate form view and yfl_ol_terminate listview
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                When use click on Generate Invoice, proceed to 
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Create account.move.id with state = draft as per Odoo base
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.partner_id = yfl_ol_terminate.partner_id
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.journal_id = yfl_ol_terminate.sub_id.template_id.journal_id
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Within account.move.line.id (s) of the account.move.id created 
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Insert product_id = yfl_ol_terminate.sub_line_id.product_id
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.line.quantity = 1
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.price_unit = yfl_ol_terminate.total_amount
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.line.sub_id = yfl_ol_terminate.sub_id
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Update yfl_ol_terminate.sub_line_id.price_unit = 0 
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Update yfl_ol_terminate.ol_id.early_termination = true
                </span>
            </p>
        </li>
    </ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Update the sale.subscription action generate invoice → check if the sale.subscription.line.id.lease_type is not None → sale.subscription.line.id.price_unit = 0 → do not generate account.move.line for those sale.subscription.line.id
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Update ylf_ol_terminate.id.ol_id.state = terminate
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Update ylf_ol_terminate.state = done
            </span>
        </p>
    </li>
</ol>

<b>CODE</b>:

```xml
<button string='Generate Invoice' name='button_generate_invoice' type='object' class='btn-secondary'/>
```

```python
def button_generate_invoice(self):
        self.ensure_one()
        if self.calculate_check:
            move = self.env['account.move'].create({
                'move_type': 'out_invoice',
                'business_type': 'easy_car_share_invoice',
                'state': 'draft',
                'date': date.today(),
                'invoice_date': date.today(),
                'partner_id': self.partner_id.id,
                'journal_id': self.subscription_id.template_id.journal_id.id,
                'currency_id': self.subscription_id.currency_id.id,
                'invoice_line_ids': [(0, 0, {
                        'name': 'Early Termination ' + str(self.ol_id.name),
                        'product_id': self.sub_line_id.product_id.id,
                        'analytic_account_id': self.sub_line_id.analytic_acc_id.id,
                        'quantity': 1.0,
                        'subscription_id': self.subscription_id,
                        'price_unit': self.total_amount,
                        'analytic_tag_ids': self.subscription_id.tag_ids
                        }),
                    ]
                })
            self.sub_line_id.price_unit = 0
            self.ol_id.write({'early_termination': True,
                              'state': 'terminate'})
            self.sub_line_id.write({'early_termination': True})
            if set(self.subscription_id.recurring_invoice_line_ids.mapped('early_termination')) == {True}:
                self.subscription_id.set_close()
            self.state = 'done'
            return move
        else:
            raise ValidationError('You will need to calculate the Operation Lease Termination first')
```


***

<h2 dir="ltr" style="line-height:1.3800000000000001;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Use Case 05: Update Status for Operation Lease and Financial Lease</span></h2><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Description | Update the Operation Lease and Financial Lease status when the subscription generate the last period of invoice
-- | --
Preconditions | Subscription is runningyfl_oepration_leases.id.early_termination = falseyfl_financial_lease.id.early_termination = false
Trigger | Generate Invoice  for subscription

</div>


<ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                When sale.subscription.recurring_next_date updated and sale.subscription.recurring_next_date >= sale.subscription.date → Get sale.subscription.line.id with analytic_account_id = sale.subscription.id
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Get sale.subscription.id.yfl_ol_id → update yfl_ol_id.state = done
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Get sale.subscription.id.yfl_financial_lease_id → update yfl_financial_lease.id.state = close
                </span>
            </p>
        </li>
    </ol>
</ol>

<b>CODE</b>: yoma_subscriptions/models/sale_subscription.py

```python
    def _recurring_create_invoice(self, automatic=False, batch_size=20):
        recurring_next_date = self.recurring_next_date.replace(day=1) #get recurring_next_date before create invoice
        end_date_of_month = monthrange(recurring_next_date.year, recurring_next_date.month)[1]
        res = super(SaleSubscription, self)._recurring_create_invoice(
            automatic, batch_size)
        if res:
            business_type = 'out_invoice'
            if self.lease_type == 'financial':
                business_type = 'out_lease'
            elif self.lease_type == 'operation':
                business_type = 'easy_car_share_invoice'
            res.write({
                'move_type': 'out_invoice',
                'invoice_date': date.today(),
                'business_type': business_type,
                'inv_start_date': recurring_next_date,
                'inv_end_date': recurring_next_date.replace(day=end_date_of_month)
            })
            for subscription_line in self.recurring_invoice_line_ids:
                if subscription_line.yfl_lease_type == 'financial' and not subscription_line.early_termination:
                    financial_lease_line_no_invoice = subscription_line.financial_lease_id.financial_lease_line_ids.filtered(
                        lambda l: not l.invoice_id)
                    if financial_lease_line_no_invoice:
                        financial_lease_line_smallest_sequence = financial_lease_line_no_invoice[
                            0]
                        financial_lease_line_smallest_sequence.write(
                            {'invoice_id': res.id})
                        if len(financial_lease_line_no_invoice) == 1:
                            subscription_line.financial_lease_id.write(
                                {'state': 'close'})
                if not self.date:
                    raise ValidationError(
                        'You must input End Date before create Invoice')
                if self.recurring_next_date >= self.date:
                    subscription_line.yfl_ol_id.write({'state': 'close'})
                    subscription_line.financial_lease_id.write(
                        {'state': 'close'})
        return res
```