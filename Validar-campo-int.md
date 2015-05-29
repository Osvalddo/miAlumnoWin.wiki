Este código valida que el campo legajo sea sólo números. Más info: http://pastebin.com/nxueCPZd

`private void txtLegajo_KeyPress(object sender, KeyPressEventArgs e)
        {
            if (!char.IsControl(e.KeyChar) && !char.IsDigit(e.KeyChar)) && (e.KeyChar != '.')) 
            {
                e.Handled = true;
            }
        }`